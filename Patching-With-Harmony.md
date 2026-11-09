Sometimes a mod only needs to add new content to the game, but often a mod will need to modify the base game's existing code. We achieve this through patching.

*Disclaimer: Harmony is a very flexible library, and there are sometimes multiple ways to achieve the same patch. This guide will usually only cover one or two of them for the sake of brevity, but more complete information can be found in the [Harmony Docs](https://harmony.pardeike.net/v2/articles/intro.html).*

## Simple Case: Postfixing

A postfix is just a method (also known as a function) that executes after another method executes. Here's a relatively simple example.

```cs
[HarmonyPatch(typeof(OneTimeInitialization), nameof(OneTimeInitialization.ExecuteEssential))]
internal static class OneTimeInitPatches
{
    [HarmonyPostfix]
    internal static void AfterExecuteEssential()
    {
        //code here
    }
}
```

The patch annotation tells Harmony which method to patch. In this case, we are patching the method named "ExecuteEssential" inside of the class "OneTimeInitialization". Using `nameof()` is helpful for avoiding typos, but supplying the string `"ExecuteEssential"` explicitly instead of calling `nameof()` would have worked as well.

Our patch method is marked as a postfix using the `[HarmonyPostfix]` annotation. We could have opted to instead name the method Postfix (which would imply to Harmony that it is a `[HarmonyPostfix]`), but that is prone to typos and is not recommended.

Our Postfix is static, and this is a hard requirement of all patch methods, they *must* be static or patching will fail. It is recommended to make the class itself static as well to ensure the compiler throws an error if the Postfix isn't static, but this is not a requirement.

*Postfixes will always execute after the original, not matter what other modders have done via patching.* It is recommended to use a Postfix whenever it is feasible, since they have the highest level of compatibility with other mods and have fewer pain points when working with async methods (more on this later).

Your mod's initializer should include code like this, which will instruct harmony to perform any patches you write automatically. If you are missing this call, you can add it yourself.
```cs
    public static void Initialize()
    {
        Harmony harmony = new(ModId);
        harmony.PatchAll();
    }
```

### Modifying the Return Value

Sometimes we want to modify the value returned by a method instead of just executing additional code. This just requires changing the return type of the patch method to match the return type of the original method.

```cs
[HarmonyPatch(typeof(PowerModel), nameof(PowerModel.GetTypeForAmount))]
internal static class GetTypeForAmountPatches
{
    [HarmonyPostfix]
    internal static PowerType ModifyTypeToReturnDebuff()
    {
        return PowerType.Debuff;
    }
}
```

Here, we are patching `PowerMode.GetTypeForAmount` to treat all powers as debuffs, regardless of their amount. We do this by returning a `PowerType` instead of returning `void`, and supplying a new return value.

### Reading the Original Return Value

Sometimes, we want to know what the method was trying to return and use that to modify the logic of our patch. We do this with parameter injection.

```cs
[HarmonyPatch(typeof(PowerModel), nameof(PowerModel.GetTypeForAmount))]
internal static class GetTypeForAmountPatches
{
    [HarmonyPostfix]
    internal static PowerType InvertReturnedType(PowerType __result)
    {
        if(__result == PowerType.Debuff)
        {
            return PowerType.Buff;
        }
        else
        {
            return PowerType.Debuff;
        }
    }
}
```

Naming an argument `__result` will result in Harmony passing in the current return value as a parameter, which will let us use that value in our logic. In this case, we are checking the value so we can return the opposite of what we were going to return.

### Checking the Parent Instance and Method Arguments

Sometimes, we want to know more information about the object we are patching. While inverting every power in the game is novel, perhaps we only want to invert Thorns to be considered a debuff when they are negative. We can do this by injecting more parameters.

```cs
[HarmonyPatch(typeof(PowerModel), nameof(PowerModel.GetTypeForAmount))]
internal static class GetTypeForAmountPatches
{
    [HarmonyPostfix]
    internal static PowerType MakeThornsADebuffWhenNegative(PowerType __result, PowerModel __instance, Decimal customAmount)
    {
        if(__instance is ThornsPower && customAmount < 0)
        {
            return PowerType.Debuff;
        }
        else
        {
            return __result;
        }
    }
}
```

We have added two additional parameters to our patch method. 

The first one is `PowerModel __instance`, which represents the object we are invoking the method on (the equivalent of the `this` keyword when writing code normally). Like with `__result`, the name of this must match exactly or Harmony won't recognize it. The `__instance` gives us much more information about the context we are executing in than we had before, as we can now check any information that currently exists on the PowerModel (such as an Owner, Amount, and so forth).

The second one is `Decimal customAmount`, which is one of the original method arguments. By matching the argument's name and type exactly, Harmony will provide them for us, and we can use them in our logic.

### Dealing With Methods That Return a Task

Many methods in Slay the Spire are async methods that return a Task. Tasks in C## represent work that may or may not be complete yet. If we postfix a method that returns a Task, that Task might not be finished by the time our method is called.

There's a very simple work around to this, we just replace the return value with a different task that waits for the original to execute before executing our logic.

```cs
[HarmonyPatch(typeof(BurningBlood), nameof(BurningBlood.AfterCombatVictory))]
internal static class BurningBloodGivesMoneyPatches
{
    [HarmonyPostfix]
    internal static async Task AfterBurningBloodHeals(Task __result, BurningBlood __instance)
    {
        await __result; //We must wait for the original Task to finish, otherwise this isn't really a postfix as much as it is a whenever-fix
        await PlayerCmd.GainGold(30, __instance.Owner);
    }
}
```
This patch gives us 30 gold after Burning Blood heals us. The most important part of this function is the initial `await __result`. Without that line, our method will not wait for Burning Blood to finish healing up before giving us gold. In order to avoid State Divergence in multiplayer, functions must always execute in the same order, so we need to always await the task before executing any additional logic.

### Dealing With Methods That Return a Task&lt;T&gt;

Methods that return a Task containing a value are nearly identical to functions that return pure Tasks, with the exception we need to be careful about keeping track of that return value.

```cs
[HarmonyPatch(typeof(CardModel), "SpendResources")]
internal static class GainGoldWhenSpendingEnergyPatches
{
    [HarmonyPostfix]
    internal static async Task<(int, int)> AfterSpending(Task<(int, int)> __result, CardModel __instance)
    {
        (int, int) amountSpent = await __result;

        await PlayerCmd.GainGold(amountSpent.Item1, __instance.Owner);

        return amountSpent;
    }
}

```

This patch gives us gold when we spend energy on a card. Like before, we are always awaiting `__result` to be confidant that our Postfix is actually running after the original code, but unlike before there's a value we need to return at the end of our method, so we store that inside of `amountSpent` and then return it after executing our logic.

Of course, there is nothing stopping us from modify the return values in our patch if we want to. We could have just as easily returned `(0, 0)` instead of the original value, or made any other modifications we wanted to.  As long as we make sure to `await __result;`, patching a Task is no different than patching any other method.

### Patching Properties

Properties are a C## language feature that make encapsulation (the process of ensuring all values are modified via a get method and a set method) easier. Since they are just fancy method calls, there's nothing stopping us from patching them the same way we would any other method.

```cs
[HarmonyPatch(typeof(CardModel), nameof(CardModel.IsUpgradable), MethodType.Getter)]
internal static class CanAlwaysUpgradePatches
{
    [HarmonyPostfix]
    internal static bool ModifyIsUpgradable()
    {
        return true;
    }
}
```

This patch makes it so the game believes we can always upgrade a card. Since `CardModel.IsUpgradable` is a property, we need to specify whether we are patching the getter or the setter. In this case, we are just patching the getter to always return true, so we add `MethodType.Getter` to our patch annotation.

### Dealing with Overloaded Methods

Sometimes a method name isn't enough to differentiate which method needs patched. `CardCmd.Discard` has two overloads, one that accepts a single `CardModel`, and one that accepts an `IEnumerable<CardModel>`. Harmony allows us to specify the types of the arguments in our patch annotation to differentiate between these.

```cs
[HarmonyPatch(typeof(CardCmd), nameof(CardCmd.Discard), typeof(PlayerChoiceContext), typeof(IEnumerable<CardModel>))]
internal static class AfterDiscardPatches
{
    [HarmonyPostfix]
    internal static async Task AfterCardsDiscarded(Task __result, PlayerChoiceContext choiceContext, IEnumerable<CardModel> cards)
    {
        await __result;
        //Additional logic here
    }
}
```

There are other ways to specify the exact method to patch, which are explained further in Harmony's Documentation under [Annotations](https://harmony.pardeike.net/v2/articles/annotations.html).

### Dealing with Abstract and Virtual Members

Patches by default only target one method. This is a problem when other classes override that method.

Consider `CardModel.OnPlay`. A postfix for `CardModel.OnPlay` will only execute when a card is played that didn't override `OnPlay` to change what happens when it is played, which nearly every card in the game does.

Typically, each override will need its own patch class, but harmony does include ways to patch multiple methods with the exact same postfix using Reflection. An explanation of this can be found in Harmony's Documentation under [Patching multiple methods](https://harmony.pardeike.net/v2/articles/annotations.html#patching-multiple-methods).


## Prefixes
> [!NOTE]
> Coming soon.

## Transpilers
> [!NOTE]
> Coming later.