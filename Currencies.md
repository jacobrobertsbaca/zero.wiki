Zero manages money, and so it is important that the representation of currency be robust and dependable.

## Details

Any time we work with money amounts, we represent it with an object designed to abstract money, as detailed in [Fowler's money pattern](https://martinfowler.com/eaaCatalog/money.html).

```cpp
struct Money {
  char[3] currency;
  long amount;
};
```

`currency` is the [ISO 4217](https://en.wikipedia.org/wiki/ISO_4217) 3-letter currency code, and `amount` is the amount specified in the currency's minor units. For instance, the minor units of USD are cents, so the amount of USD $17 would be `1700`.
