# Electronics and VLSI projects

[Anshul Patil](https://github.com/7AnshulP) · VIT

These eight case studies describe team projects. Results come from our course reports. The VeriTriage section links to the team’s source code.

[SRAM](#apb-sram-controller) · [Verification](#veritriage) · [FPGA](#fpga-telemetry) · [Embedded systems](#embedded-systems) · [Signals and forecasting](#signals-and-forecasting)

## APB SRAM controller

**ASIC design · Memory built-in self-test and repair · 90 nm**

A processor accesses SRAM through an AMBA APB slave. During self-test, a test engine takes control of memory and runs March C− or MATS+ patterns. A mismatch identifies a failing address. The repair logic can redirect two distinct faulty words to spare storage.

| Stage | Team results |
| --- | --- |
| RTL simulation | 16 of 16 self-checking regression tests passed |
| Synthesis | 3,718 cells |
| Equivalence | 2,203 compare points verified |
| Physical design | 3,801 cells in the final layout, with positive setup and hold slack at 200 MHz |

**Design limit.** A third distinct faulty word exhausts the two spares. A useful boundary test would inject two faults at the same address, then a fault at a second address, and check that the first address consumes only one spare.

## VeriTriage

**Physical design · CircuitNet-N28 · XGBoost · SHAP**

[View the team’s source code](https://github.com/thetushardudeja1/VeriTriage)

Can placement data flag a likely sign-off problem before a full check finishes? We extracted 42 features, including cell density and macro distribution, and trained a separate classifier for each check. SHAP highlights which features contributed to a prediction.

| Prediction | Reported accuracy |
| --- | ---: |
| IR drop | 85.1% |
| Design rule violations | 83.2% |
| Routing congestion | 93.2% |

**How to use the results.** Prioritize layouts most likely to fail for early review. Overall accuracy can hide missed violations, so final sign-off still requires the engineering checks.

## FPGA telemetry

**Embedded gateway · AWS IoT Core · Lambda · DynamoDB**

The design pairs an FPGA ring oscillator with external sensors. An ESP32 gateway forwards telemetry to AWS IoT Core. Lambda calculates a health score, DynamoDB stores the record, and a read API supplies the dashboard.

| Cloud pipeline test | Result |
| --- | ---: |
| Samples available through the read API | 12 of 12 |
| Observation window | 487.03 seconds |
| Score range | 91.60–96.16 |

The test demonstrated ingestion, scoring and retrieval. Calibrating the proposed sensor against temperature and voltage changes remains an open step before using the score to estimate silicon ageing.

## Embedded systems

### Two-axis camera gimbal

An Arduino Uno reads an MPU6050 and combines accelerometer and gyroscope data with a complementary filter at 100 Hz. A PD controller drives the prototype’s servos. The simulation study compared PD, linear quadratic regulator (LQR) and fuzzy logic controllers using settling time, overshoot and accumulated tracking error.

### Fall detection and heart-rate monitor

An ESP32 runs a multi-stage state machine on MPU6050 motion data. A MAX30105 supplies the optical pulse signal. An OLED shows readings locally and a buzzer signals a detected event. This was a classroom prototype without clinical validation.

### Smart navigation stick

The Arduino prototype uses ultrasonic ranging for obstacles and a separate water sensor for wet surfaces. Buzzer timing communicates obstacle proximity, while LEDs show sensor states. Testing both inputs together matters because a puddle and an obstacle can occur at the same time.

## Signals and forecasting

### ECG beat classification

A convolutional encoder learns local waveform shapes, and a Transformer combines information across the signal. The training workflow starts with self-supervised pretraining and then fine-tunes the encoder with labelled beats for multiclass classification.

### ATM cash demand

We generated one year of daily transactions, tested for demand patterns and compared four forecasting methods. The practical question was how much cash to load on different days. Performance on real ATM withdrawals remains to be established.
