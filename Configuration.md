# Configurable properties for advices


| Advice                    |  Property             | Values       | Default      | Comment
|---------------------------|-----------------------|--------------|--------------|-------------|
|Common properties          |logging                | true/false   | false        |             |
|                           |enabled                | true/false   | true         |             |
|                           |load                   | true/false   | true         |             |
|                           |checkCallRepeats       | true/false   | true         |             |
|                           |sendStackTrace         | true/false   | true         |             |
|                           |maxStackTraceElements  | true/false   | true         |             |
|---------------------------|-----------------------|--------------|--------------|-------------|
|JavaxServletAdvice         |attachCorrelator       | true/false   | true         |             |
|                           |headerCorrIDName       | String       | REMORA_CORR  |             |
|                           |headerPrefix           | String       | HDR_         |             |
|                           |cookiePrefix           | String       | CKIE_        |             |
|---------------------------|-----------------------|--------------|--------------|-------------|
