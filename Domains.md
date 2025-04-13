# Domains

A domain can be summarized as the problem set of an application.
An E-commerce app's domain is geared around selling things online.
An appointment domain deals with scheduling or managing appointments.
The domain layer of an application is where architectures such as the Onion Architecture codify the business rules of a particular domain.

## Rich Domains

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
