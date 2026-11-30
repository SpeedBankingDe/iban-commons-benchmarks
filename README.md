# IBAN Commons Benchmarks

A performance comparison module using the [**Java Microbenchmark Harness (JMH)**](https://github.com/openjdk/jmh) to evaluate throughput and memory allocation of different IBAN and BIC libraries in the Java ecosystem.

If you feel other libraries should be included, or have suggestions for this suite, please get in touch.

## <picture><source media="(prefers-color-scheme: dark)" srcset=".github/icons/target-dark.svg"><img src=".github/icons/target.svg" height="20" alt=""></picture> Benchmark Scope

`IbanBenchmarks` has three groups, covering validation of valid and invalid IBANs as well as IBAN creation from components:

| Benchmark  | Library                                                                            | Description                                              |
|:----------:|:-----------------------------------------------------------------------------------|:---------------------------------------------------------|
|   `bmv1`   | [`iban-commons` (de.speedbanking)](https://github.com/SpeedBankingDe/iban-commons) | High-performance ASCII-math validation - **valid** IBANs |
|   `bmv2`   | [`iban4j` (org.iban4j)](https://iban4j.org/)                                       | Exception-based validation - **valid** IBANs             |
|   `bmv3`   | [`Apache Commons Validator`](https://commons.apache.org/proper/commons-validator/) | Regex-based IBAN validation - **valid** IBANs            |
|   `bmv4`   | [`garvelink iban` (nl.garvelink.oss)](https://github.com/barend/java-iban)         | Object-oriented parsing - **valid** IBANs                |
|   `bmv5`   | [`jbanking` (fr.marcwrobel)](https://github.com/marcwrobel/jbanking)               | Feature-rich banking toolkit - **valid** IBANs           |
|   `bmi1`   | `iban-commons`                                                                     | Same as bmv1 - **invalid** IBANs (rejection cost)        |
|   `bmi2`   | `iban4j`                                                                           | Same as bmv2 - **invalid** IBANs (rejection cost)        |
|   `bmi3`   | `Apache Commons Validator`                                                         | Same as bmv3 - **invalid** IBANs (rejection cost)        |
|   `bmi4`   | `garvelink iban`                                                                   | Same as bmv4 - **invalid** IBANs (rejection cost)        |
|   `bmi5`   | `jbanking`                                                                         | Same as bmv5 - **invalid** IBANs (rejection cost)        |
|   `bmb1`   | `iban-commons`                                                                     | IBAN creation from bank code and account number (DE)     |
|   `bmb2`   | `iban4j`                                                                           | Same as bmb1                                             |
|   `bmb3`   | `iban-commons`                                                                     | IBAN creation with calculated national check digit (FR)  |

The builder group only covers `iban-commons` and `iban4j`, the other libraries offer no comparable API to build an IBAN from its components. `bmb3` only covers `iban-commons`, since iban4j expects the national check digit to be passed in.

The test dataset uses compact (unformatted) IBAN strings of the SEPA countries, evenly distributed and generated randomly per run to prevent JIT over-specialization. Exotic registry entries are left out, since they hardly matter in day-to-day payments.
Each invalid IBAN is derived from a valid one via `RandomIban.invalidString()`, which applies one of six sabotage strategies with equal probability:
incrementing a check digit (triggering a Mod-97 failure), replacing the country code with the non-registered code XY, substituting a valid but mismatched ISO 3166 country code, injecting a letter into the numeric BBAN section, swapping two adjacent characters (transposition), or truncating the string below the minimum structural length.

### A note on `-XX:-StackTraceInThrowable`

All forks run with this JVM flag, which suppresses stack trace generation.
This isolates the **pure algorithmic cost** of validation and makes the comparison fair for libraries that use exceptions for control flow (notably `iban4j`).
It does **not** reflect default production behaviour.
For a production-realistic measurement, remove the flag from `@Fork` and re-run.

`BicBenchmarks` compares BIC validation of `iban-commons` (`bmv1`/`bmi1`), `iban4j` (`bmv2`/`bmi2`) and `jbanking` (`bmv3`/`bmi3`), again on valid and invalid input.

## <picture><source media="(prefers-color-scheme: dark)" srcset=".github/icons/settings-dark.svg"><img src=".github/icons/settings.svg" height="20" alt=""></picture> Requirements & Environment

* **JDK** - [Java 21 or higher](https://adoptium.net/de/temurin/releases)
* **Build Tool** - [Apache Maven 3.9+](https://maven.apache.org/)
* **OS** - Linux (recommended for CPU affinity via `taskset`) or Windows

## <picture><source media="(prefers-color-scheme: dark)" srcset=".github/icons/rocket-dark.svg"><img src=".github/icons/rocket.svg" height="20" alt=""></picture> Building and Execution

The project uses the `maven-shade-plugin` to produce a single executable JAR containing all dependencies including the JMH runner.

### 1. Build the Executable JAR

```bash
mvn clean package
# or simply (defaultGoal is clean package):
mvn
```

This produces `target/iban-commons-benchmarks.jar` and copies the run scripts to `target/`.

### 2. Run Automated Benchmarks

The provided scripts detect system information, configure SerialGC for minimal measurement noise, and - on Linux - pin execution to a single CPU core to minimise measurement jitter.

**Linux:**
```bash
./target/run-iban-benchmarks.sh
./target/run-bic-benchmarks.sh
```

**Windows:**
```batch
target\run-iban-benchmarks.cmd
target\run-bic-benchmarks.cmd
```

Or run the JAR directly with standard JMH options:

```bash
# Run all IBAN benchmarks
java -jar target/iban-commons-benchmarks.jar IbanBenchmarks

# Run only the valid-IBAN group with custom iteration settings
java -jar target/iban-commons-benchmarks.jar "IbanBenchmarks.*bmv" -i 10 -r 5s

# Run with GC profiling
java -jar target/iban-commons-benchmarks.jar IbanBenchmarks -prof gc
```

Results are written as `.log` and `.json` to `target/` and automatically archived to `benchmarks/history/` for regression tracking.

## <picture><source media="(prefers-color-scheme: dark)" srcset=".github/icons/chart-bar-dark.svg"><img src=".github/icons/chart-bar.svg" height="20" alt=""></picture> Results & Visualization

To visualize results interactively:

1. Go to **[JMH Visualizer](https://jmh.morethan.io/)**.
2. Drag and drop the `.json` file from `target/` or `benchmarks/history/`.

### Latest Performance Snapshot (2026-11-30)

Measured with **iban-commons 1.8.15** on **Intel(R) Core(TM) i7-1165G7 @ 2.80GHz**, **OpenJDK 25.0.3**, Linux,
single core (`taskset -c 0`), SerialGC, `-XX:-StackTraceInThrowable`.
3 forks x 5 iterations x 2 s each. Competing libraries in the versions declared in `pom.xml`.

#### Valid IBANs (best-case / accept path)

|   #   | Library              |  Throughput (ops/s) |  Memory (B/op) | vs. iban-commons |
|:-----:|:---------------------|--------------------:|---------------:|:----------------:|
| bmv1  | **iban-commons**     |       **7,711,968** |          **0** |     baseline     |
| bmv2  | iban4j               |           3,908,379 |            603 |   ~2.0x slower   |
| bmv5  | jbanking             |           3,581,575 |            385 |   ~2.2x slower   |
| bmv3  | Apache Commons       |           2,632,103 |            472 |   ~2.9x slower   |
| bmv4  | Garvelink            |           2,022,759 |            715 |   ~3.8x slower   |

#### Invalid IBANs (rejection path)

|   #   | Library              |  Throughput (ops/s) |  Memory (B/op) | vs. iban-commons |
|:-----:|:---------------------|--------------------:|---------------:|:----------------:|
| bmi1  | **iban-commons**     |      **11,385,431** |          **0** |     baseline     |
| bmi5  | jbanking             |           6,770,468 |            192 |   ~1.7x slower   |
| bmi3  | Apache Commons       |           5,494,728 |            266 |   ~2.1x slower   |
| bmi4  | Garvelink            |           2,257,834 |            556 |   ~5.0x slower   |
| bmi2  | iban4j               |           1,961,837 |          1,112 |   ~5.8x slower   |

#### IBAN creation from components

|   #   | Library                        |  Throughput (ops/s) |  Memory (B/op) |
|:-----:|:-------------------------------|--------------------:|---------------:|
| bmb1  | **iban-commons** (DE)          |       **6,332,460** |        **120** |
| bmb2  | iban4j (DE)                    |           2,650,006 |          1,508 |
| bmb3  | **iban-commons** (FR, NCD)     |       **3,024,968** |        **128** |

#### BICs

|   #   | Library              | Valid (ops/s) | Invalid (ops/s) |  Memory (B/op) |
|:-----:|:---------------------|--------------:|----------------:|---------------:|
| bmv1/bmi1 | **iban-commons**    | **36,310,700** | **51,062,190** |          **0** |
| bmv3/bmi3 | jbanking         |    34,563,597 |      31,767,506 |          46-48 |
| bmv2/bmi2 | iban4j           |    18,897,027 |       9,271,489 |        144-215 |

Memory figures (B/op) from JMH `gc.alloc.rate.norm` profiler.

### Key Takeaways

**iban-commons is consistently fastest** across valid and invalid IBANs and BICs, and it is the only
library that validates without any heap allocation. Its IBAN rejection path is still faster than
its accept path, because many invalid IBANs fail the length or country code check before the
Mod-97 computation is reached.

**Compared to 1.8.14**, iban-commons is about 23% faster on valid IBANs and about 30% faster when
building a German IBAN, as the Mod-97 checksum now reduces its running total only every 16 digits
or so. The rejection path is unchanged. Both versions were measured alternately in three rounds in
the same session, so the figures do not depend on the measuring conditions of an earlier run.
The French builder (`bmb3`) looks slower than in the previous snapshot, but 1.8.14 did not compute
the national check digit there, 1.8.15 does.

**The validation datasets changed**: they now consist of SEPA IBANs only, evenly distributed across
the countries, instead of all registry entries. This shifts the figures of all libraries, so they
are not directly comparable to the previous snapshot. jbanking loses most on the accept path, about
17%, and drops behind iban4j there.

**jbanking** remains the strongest challenger on invalid IBANs and comes close on valid BICs.
**iban4j** ranks second on valid IBANs, but allocates heavily and falls back on the rejection path,
where its exception-based API creates exception objects even though `-XX:-StackTraceInThrowable`
removes the stack trace cost. The same applies to **Garvelink**.

> **Note:** Earlier snapshots were taken on OpenJDK 21 and partly with ParallelGC and fewer forks.
> They are kept in `benchmarks/history/` but are not directly comparable to the figures above.
