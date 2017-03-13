## IAggregate

Any implementation of an aggregate must implement the [`IAggregate`](https://github.com/RagtimeWilly/Tangram/blob/master/src/Tangram/IAggregate.cs) interface. This allows the event stores to access necessary information to save and loads aggregates.

It is recommended that you use the provided base class ([`AggregateBase`](https://github.com/RagtimeWilly/Tangram/blob/master/src/Tangram/AggregateBase.cs)) when implementing an aggregate. This will allow you to focus entirely on implementing the domain logic of your aggregate.

## The initial event

As everything in the aggregate is represented by an event that has occurred, it is necessary that an event is raised for the initial creation of each aggregate.

The recommended pattern to achieve this is to use a combination of a static factory method and a private constructor:

```
public Customer()
{
    RegisterHandler<CustomerCreated>(Apply);
}

private Customer(Guid id)
    : this()
{
    RaiseEvent(new CustomerCreated(id));
}

public static Customer Create(Guid id)
{
    return new Customer(id);
}
```

Note that the handler registration occurs in the empty constructor as this is what the event store will use when loading an aggregate.

We then need to add a handler to apply the CustomerCreated event:

```
private void Apply(CustomerCreated evt)
{
    Id = evt.Id;
    _balance = 0;
}
```

## More events

Each method on an aggregate should raise an event to be applied which in turn will update any necessary state for that action. If using the base class you can do this via the `RaiseEvent(IEvent evt)` method.

For example, an operation that updates a customer's balance might look like:

```
public void UpdateBalance(double newBalance)
{
    if (newBalance < 0)
        throw InvalidOperationException("Balance must be greater or equal to 0");

   RaiseEvent(new CustomerBalanceUpdated(Id, newBalance));
}
```

Note that any necessary validation is handled in this method. This is important as any events which can result in errors that make it to the event store can compromise the ability to re-load the aggregate.

We then need to add an `Apply` method to handle this event:

```
private void Apply(CustomerBalanceUpdated evt)
{
    _balance = evt.NewBalance;
}
```

And register this in the base constructor:

```
public Customer()
{
    RegisterHandler<CustomerCreated>(Apply);
    RegisterHandler<CustomerBalanceUpdated>(Apply);
}
```

### Snapshotting

For information about adding snapshotting to aggregates please see [using snapshots](https://github.com/RagtimeWilly/Tangram/wiki/Using-snapshots)

### Full example

The full aggregate class described above would be:

```
public class Customer : AggregateBase
{
    public Customer()
    {
        RegisterHandler<CustomerCreated>(Apply);
        RegisterHandler<CustomerBalanceUpdated>(Apply);
    }

    private Customer(Guid id)
        : this()
    {
        RaiseEvent(new CustomerCreated(id));
    }

    public double Balance { get; private set; }

    public static Customer Create(Guid id)
    {
        return new Customer(id);
    }

    public void UpdateBalance(double newBalance)
    {
        if (newBalance < 0)
            throw InvalidOperationException("Balance must be greater or equal to 0");

        RaiseEvent(new CustomerBalanceUpdated(Id, newBalance));
    }

    private void Apply(CustomerCreated evt)
    {
        Id = evt.Id;
        Balance = 0;
    }

    private void Apply(CustomerBalanceUpdated evt)
    {
        Balance = evt.NewBalance;
    }
}
```