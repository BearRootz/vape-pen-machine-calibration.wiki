This page provides an overview of the system architecture for the Vape Pen Manufacturing Machine Calibration project.

## Components

### Sensor

The `Sensor` class represents a sensor used for monitoring various parameters like temperature, pressure, and humidity.

### Machine

The `Machine` class represents a manufacturing machine that needs to be calibrated. It includes methods for adjusting settings based on sensor readings.

### CalibrationController

The `CalibrationController` class coordinates the calibration process, using data from sensors to adjust the machine settings.

## Data Flow

1. **Initialization**: Sensors and machines are initialized.
2. **Data Collection**: Sensors collect real-time data on various parameters.
3. **Data Processing**: The `CalibrationController` processes the sensor data.
4. **Adjustment**: The `CalibrationController` adjusts the machine settings based on the sensor data.
5. **Verification**: The system verifies that the adjustments are correct.

## Diagrams

### Class Diagram

```plaintext
+-------------------+     +-------------------+
|    Calibration    |     |       Sensor      |
|    Controller     |     |-------------------|
|-------------------|     | - id: Number      |
| - machine: Machine|     | - type: String    |
| - sensors: Sensor[]|    |-------------------|
|-------------------|     | + getReading():   |
| + calibrate(): void|----|   Number          |
+-------------------+     +-------------------+
        |
        |
        |       +-------------------+
        |       |      Machine      |
        |       |-------------------|
        +------>| - id: Number      |
                | - type: String    |
                | - settings: {}    |
                |-------------------|
                | + adjust(Number): |
                |   void            |
                +-------------------+
```

This diagram shows the relationships between the main components of the system.

For more details, check out the source code in the src directory.