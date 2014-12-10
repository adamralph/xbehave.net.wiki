Of course!

You can use any isolation library you like with xBehave.net.

Our recommendation is [FakeItEasy](http://fakeiteasy.github.io/).

E.g.
```csharp
using FakeItEasy;

public class CandyShopFeature
{
    [Scenario]
    public void BuyingCandy(ICandy lollipop, ICandyShop shop, SweetTooth developer)
    {
        "Given a shop with a top selling candy"
            .f(() =>
            {
                lollipop = A.Fake<ICandy>();
                shop = A.Fake<ICandyShop>();
                A.CallTo(() => shop.GetTopSellingCandy()).Returns(lollipop);
            });

        "And a sweet tooth developer"
            .f(() => developer = new SweetTooth());

        "When the developer buys the tastiest candy from the shop"
            .f(() => developer.BuyTastiestCandy(shop));

        "Then the developer should have bought the top selling candy"
            .f(() => A.CallTo(() => shop.BuyCandy(lollipop)).MustHaveHappened());
    }
}
```