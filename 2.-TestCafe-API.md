## Fixtures and tests

`fixture(name)`, `test(name, fn(t))` - definiujemy fixture oraz testy

`fixture.page(url)`, `test.page(url)` - początkowa strona

`fixture.skip(name)`, `test.skip(name, fn(t))` - pomijanie fixture oraz testów

`fixture.only(name)`, `test.only(name, fn(t))` - oznaczenie fixture oraz testów

`fixture.meta(key, value)`, `fixture.meta({ key: value, ... })` - metadane fixture

`test.meta(key, value)`, `test.meta({ key: value, ... })` - metadane testów

`fixture.before(fn(fixtureCtx))`, `fixture.after(fn(fixtureCtx))` - hook-i przed i po fixture

`fixture.beforeEach(fn(t))`, `fixture.afterEach(fn(t))` - hook-i przed i po testach fixture

`test.before(fn(t))`, `test.after(fn(t))` - hook-i przed i po teście

`t.ctx`, `t.fixtureCtx` - współdzielenie danych

## Test controller

`t.setTestSpeed(factor)`

`t.setPageLoadTimeout(millisec)`
