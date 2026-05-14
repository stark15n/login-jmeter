# Login Performance Test - JMeter

## Tecnologías usadas

- Apache JMeter 5.6+
- Java
- GitHub

---

## Estructura del proyecto

```bash
data/
reports/
test-plan/
```

---

## Ejecución desde JMeter

1. Abrir login-test.jmx
2. Ejecutar el Thread Group
3. Revisar Aggregate Report

---

## Ejecución desde terminal

1. Ejecutar el siguiente comando
```bash
jmeter -n \
-t test-plan/login-test.jmx \
-l reports/results.jtl \
-e \
-o reports/html-report
```
2. Visualizar el reporte desde Terminal

```bash
open reports/html-report/index.html
```

---

## Escenario implementado

- Login load test
- Parametrización desde CSV
- Validación response time < 1.5s
- Validación error rate < 3%
- Throughput aproximado de 20 TPS
