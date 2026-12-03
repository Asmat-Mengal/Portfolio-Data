A Spring Boot controller has one job. It receives a request, hands the work to someone else, and returns a response.

When controllers do more than that, a project gets harder to change. This post explains the rule I follow, and why it keeps my code calm.

## The problem with fat controllers

It is easy to start with logic inside the controller. The endpoint works, the demo looks fine, and everything is in one place.

Then a second endpoint needs the same rule. You copy it. Later the rule changes. You update one copy and forget the other. Now the system gives two different answers to the same question.

Fat controllers also make testing slow. To test a business rule, you must start the web layer and build a fake request. The rule is simple. The test is not.

## What a controller should do

I keep controllers to three tasks:

- Accept and validate the input.
- Call one service method.
- Return the right status code and body.

Everything else belongs somewhere else.

## An example

Here is a controller that does too much. It validates, calculates a discount, and saves the order.

```java
@PostMapping("/orders")
public ResponseEntity<Order> create(@RequestBody OrderRequest request) {
    if (request.getItems().isEmpty()) {
        return ResponseEntity.badRequest().build();
    }
    double total = 0;
    for (Item item : request.getItems()) {
        total += item.getPrice() * item.getQuantity();
    }
    if (total > 10000) {
        total = total * 0.95;
    }
    Order order = new Order(request.getCustomerId(), total);
    return ResponseEntity.ok(orderRepository.save(order));
}
```

The discount rule is hidden inside a web method. No other part of the system can reuse it.

Here is the same endpoint, kept thin.

```java
@PostMapping("/orders")
public ResponseEntity<OrderResponse> create(@Valid @RequestBody OrderRequest request) {
    OrderResponse created = orderService.createOrder(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(created);
}
```

The controller now reads like a sentence. Receive the request, create the order, return the result.

The decisions move into a service.

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final PricingPolicy pricingPolicy;

    public OrderService(OrderRepository orderRepository, PricingPolicy pricingPolicy) {
        this.orderRepository = orderRepository;
        this.pricingPolicy = pricingPolicy;
    }

    public OrderResponse createOrder(OrderRequest request) {
        BigDecimal total = pricingPolicy.calculateTotal(request.getItems());
        Order saved = orderRepository.save(new Order(request.getCustomerId(), total));
        return OrderResponse.from(saved);
    }
}
```

Notice a small fix along the way. Money should use `BigDecimal`, not `double`. Moving the logic into its own class made that mistake easy to spot and easy to correct.

## Why this helps

**The rules live in one place.** If the discount changes, I edit `PricingPolicy`. Nothing else needs to move.

**Tests are fast.** A service is plain Java. I can test it without starting a web server or building a request.

**Other entry points can reuse the logic.** A scheduled job or a message listener can call the same service. No one has to copy code.

**The code is easier to read.** Someone new to the project can scan the controllers to learn what the API does. They read the services only when they need to know how.

## Where validation and errors belong

Shape checks, such as "this field is required", belong on the request object with annotations like `@Valid` and `@NotNull`.

Business rules, such as "this customer cannot order more than the stock allows", belong in the service. The service throws a clear exception when a rule fails.

A single `@RestControllerAdvice` class then turns those exceptions into clean error responses. The controllers stay free of try and catch blocks.

## A quick check

> If I can explain a controller method in one sentence, it is thin enough.

When I review my own code, I ask three questions:

- Does this method contain an `if` that expresses a business rule?
- Does it loop over data to calculate something?
- Does it talk to the database directly?

If the answer to any of these is yes, that code probably belongs in a service.

## A small habit with a long payoff

Thin controllers do not make a project clever. They make it easy to change, and that matters most when a real product keeps growing.

If you are building a Spring Boot API and want a second pair of eyes on its structure, [get in touch](/contact).
