# Domains

A domain is the problem set of an application.
An E-commerce app deals with the selling of goods/services online.
A doctor's office app may deal with the scheduling or management of appointments.
A domain is not code, an application, or a layer in an application - it is the reason for the application's existence and extends to business processes and people.

# Domain Layers

A domain layer is a layer of an app where the the business rules of a domain are codified.
Architectures often seek to isolate this layer since it tackles the core logic of an app.
Code here often answers the question, "What can I do in this app?"

There may be more than one domain layer in a domain depending on the structure of the app.
For example, an E-commerce app may be split into several subdomains such as ordering, billing, packing, shipping, etc..
Each of these 

Code that directly accesses secondary storage or manipulates a user interface would typically not be located in a domain layer.

While acknowledging the nuanced differences of the terms, it is common for the terms domain, model, and system to be used interchangeably.

# Domain Driven Design

Domain Driven Design is an umbrella term for a set of principles, techniques, strategies, and methodologies for building software with a heavy focus on successfully modeling a domain.

# Rich Domains

Rich domain models are perhaps most easily explained by contrasting them with their opposite - anemic domain models.

```csharp
// <remarks>A pale, sickly model</remarks>
public class Order
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public List<LineItem> LineItems { get; } = [];
}
```

This `Order` class represents the shape of the data, but nothing else.
We can write entire programs with classes like these.
But it lacks one half of what makes object-oriented programming work - functionality.

> A class is a collection of objects and a collection of operations on those objects.

&mdash; Wayne Gretzky, probably

If we take the advice of that sage hockey player, we can build a richer domain model by encapsulating its functionality as well as its shape.

```csharp
// <remarks>The model she tells you not to worry about</remarks>
public class Order
{
    private List<LineItem> _lineItems = [];

    public Order(Guid id, Guid customerId, params LineItem[] lineItems)
    {
        Id = id;
        CustomerId = customerId;
        foreach (var li in lineItems)
            Add(li);
    }

    public Guid Id { get; }
    public Guid CustomerId { get; }
    public IReadOnlyList<LineItem> LineItems => _lineItems;

    public Order Add(LineItem lineItem)
    {
        if (!_lineItems.Contains(lineItem))
            _lineItems.Add(lineItem);

        return this;
    }
}
```

One of the strengths of this style of model is that it more clearly communicates its functionality as well as its *intent*:
* `Id` and `CustomerId` are immutable so this class isn't about editing them
* the constructor indicates what must be present to instantiate an `Order`
* the `LineItems` property improves encapsulation by preventing clients from manipulating the collection
* the `Add(LineItem)` function indicates that this class controls the process of adding `LineItem`s
  * it also handles the rule that duplicates not be allowed

And while you can apply design patterns to either type of domain, I believe they primarly exist to solve problems in rich domains.
