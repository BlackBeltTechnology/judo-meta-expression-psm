# AGENTS.md — `adapter-psm-test/src/test/java/hu/blackbelt/judo/meta/expression/runtime`

Runtime validation tests: build Expression models and validate them against a PSM model with `ExpressionValidatorOnPsm.validateExpressionOnPsm`.

| File | Purpose |
| --- | --- |
| `ExpressionModelForTest.java` | Factory `createExpressionModel()` builds one large Expression model over `demo::entities` types such as `Order`, `Customer` and `Product`. Not a test: no assertions. |
| `FullPsmTest.java` | `test()` validates the `ExpressionModelForTest` model against the PSM and expects no exception. `setUp` asserts the expression model is valid. |
| `IllegalPsmTest.java` | `test()` expects `ExpressionValidationException`. The expression navigates `shippers` from `InternationalOrder` to `companyName`. `setUp` asserts the expression model is valid. |
| `MeasuredTest.java` | `testAdditionOfMeasuredConstants` builds four expressions in `setUp` and expects exactly one error, `MeasureOfAdditionIsValid` for `1[kg] + 10`. |
| `MinimalExpressionFactory.java` | Package-private abstract class. Static `createMinimalExpression()` returns integer, decimal, string, boolean, literal and `MeasureName` objects, plus a measured decimal in `kilogram`. Not a test. |
| `MinimalPsmTest.java` | `setUp` loads `MinimalExpressionFactory.createMinimalExpression()` and asserts it is valid. `test()` validates it on the PSM and expects no exception. |
