# Unity Test Template

```csharp
using NUnit.Framework;

public sealed class GameplayLogicTests
{
    [Test]
    public void CalculateDamage_ClampsNegativeInputToZero()
    {
        Assert.That(GameplayLogic.CalculateDamage(-5f), Is.EqualTo(0f));
    }
}
```

Play Mode tests should use `UnityEngine.TestTools.UnityTest`, avoid real-time waits where possible, and stay inside the test assembly's allowed references.
