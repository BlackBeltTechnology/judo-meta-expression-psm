# AGENTS.md — `adapter-psm-test/src/test/java/hu/blackbelt/judo/meta/expression/adapters/psm`

JUnit tests of `PsmModelAdapter` and `PsmMeasureProvider`, plus dual EVL and Java validation tests of Expression models on PSM.

| File | Purpose |
| --- | --- |
| `AbstractExpressionPsmValidationTest.java` | Base of the dual tests: `initModels()` and `runValidation(expectedErrors, expectedWarnings)`. EVL path collects constraint names from `EvlScriptExecutionException`. Warnings are ignored when `expectedWarnings` is null. Javadoc `@see ExpressionEpsilonValidator` names a class that is not imported. |
| `ExpressionPsmValidationPerformanceTest.java` | Class tagged `performance`: `benchmarkEvlValidation`, `benchmarkJavaSequentialValidation`, `benchmarkJavaParallelValidation`, `compareAllValidationModes`. Timings are logged only. Only model validity is asserted, in `setUp`. |
| `ExpressionPsmValidationTest.java` | Parameterized dual-validator tests with `@EnumSource(ValidatorType.class)`: `testValidDecimalArithmetic`, `testMeasuredAdditionCompatible`, `testMeasuredAdditionIncompatible`. Only the incompatible case, `1kg + 10`, expects `MeasureOfAdditionIsValid`. |
| `PsmMeasureProviderTest.java` | Tests `PsmMeasureProvider` against the demo measures: `getMeasureNamespace`, `getMeasure`, `getBaseMeasures`, `getUnitByNameOrSymbol`, `getMeasures`. `testGetMeasures` asserts a count of 7. |
| `PsmMeasureSupportTest.java` | Tests `getUnit(EntityType, attributeName)` on `Product` attributes: unmeasured, measured, unknown unit, non-numeric and missing attributes. The `getMeasureElement` helper is defined but never called. Contains a `//TODO`. |
| `PsmModelAdapterDimensionTest.java` | Tests `MeasureAdapter.getDimension` with a Mockito-mocked `ModelAdapter` on an empty resource. `testDerivedMeasuresChanged` has no `@Test` annotation, so it never runs. |
| `PsmModelAdapterTest.java` | Main `PsmModelAdapter` tests on the demo PSM: type names, `get(TypeName)`, `getReference`, `getAttribute`, `getSuperTypes`, `contains`, `getUnit`. `testIsDurationSupportingAddition` calls `time.get()` before `assertTrue(time.isPresent())`. |
| `PsmTestModelGenerator.java` | Builds a synthetic PSM model (`generatePsmModel`) and an Expression model (`generateExpressionModel`) for the performance test. Class javadoc claims 10,000+ elements; `getExpectedElementCount()` returns 1820. Field `random` is never used. |
| `ValidatorType.java` | Enum `ValidatorType` with `EVL` and `JAVA`, selecting the validator in the dual tests. Javadoc maps `EVL` to `ExpressionValidator.validateExpression()` and `JAVA` to `ExpressionZetaValidator.validateExpression()`. |
