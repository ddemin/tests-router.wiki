### Purpose
This library helps to router yours parallel tests to different environments and allows to use personal environment settings for each parallel test
### Installation (Gradle + TestNG)
1. Add JitPack repo `maven { url "https://jitpack.io" }`
2. Add dependency `compile 'com.github.ddemin:tests-router:0.2'`
3. Be sure that test task has testNG() section with `setParallel("instances")`
### System Properties
1. `router.envs.dir` - relative path from src/test/resources. This folder will be scan and all subdirectories (non-recursive) will be transformed to 'environments' 
2. `router.envs.default` - name of environment that will be used by test entity if no environment will be provided to constructor. Otherwise, name 'any' will be used, that means this test entity will be routed to any available environment