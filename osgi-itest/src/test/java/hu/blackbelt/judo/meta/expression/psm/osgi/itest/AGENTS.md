# AGENTS.md — `osgi-itest/src/test/java/hu/blackbelt/judo/meta/expression/psm/osgi/itest`

PAX Exam OSGi integration tests: start Karaf with the judo Expression and PSM bundles and validate an Expression model on PSM inside the container.

| File | Purpose |
| --- | --- |
| `ExpressionWithPSMAdapterBundleITest.java` | JUnit 4 `@RunWith(PaxExam.class)` test. `config()` provisions the `northwind-psm` and `t002` models as bundles next to five judo bundles. `testModelValidation` expects `MeasureOfAdditionIsValid` for `1[kg] + 10`. `populateExpressionModel(ExpressionModel model)` ignores the `model` parameter and uses the field `expressionModel`. |
| `KarafFeatureProvider.java` | Static PAX Exam helpers: `karafConfig(Class)`, `configureVmOptions()`, `getOsgiService(...)`, `waitWebPage(String)`. The key passed to `systemProperty` in `configureVmOptions()` has a stray backtick after `osgi.`, so the intended property is not set. `getFreePort()` prints to stdout. |
