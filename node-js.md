При выполнении долгого цикла его надо разбивать на составляющие "nextTick".
macroTask - Immediate, обращение к libUv
microTast - nextTick, Promise
macroTask - после завершения работы js передается libUv.
microTast - выполняется после всех синхронных операций, до окончания событийного цикла.
