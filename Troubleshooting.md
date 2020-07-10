*Problem:* Getting the "java.lang.VerifyError"

*Solution:* some of the instrumented classes seems to be compiled with version prior to Java 1.5. You can enable property "java15safe" in `remora.properties`, this should fix the problem.

```
<..>
com.jkoolcloud.remora.advices.BaseTransformers.java15safe=true

<..>
```