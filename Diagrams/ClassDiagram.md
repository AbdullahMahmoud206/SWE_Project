# Smart Environment Station - Class Diagram

## This class diagram represents the structure of the Smart Environment Station system, illustrating the relationships between its classes and their attributes and methods.

```mermaid
classDiagram
    direction TB

    %% ==================== ENUMERATIONS ====================
    class SensorType {
        <<enumeration>>
        TEMPERATURE
        HUMIDITY
        LIGHT_INTENSITY
    }

    class ReadingState {
        <<enumeration>>
        NOT_MEASURED
        READING
        VALID
        INVALID
        THRESHOLD_EXCEEDED
        NOT_THRESHOLD_EXCEEDED
        STORED_IN_DB
        NOTIFIED
        SHOWED
    }

    class SyncStatus {
        <<enumeration>>
        PENDING
        SAVED
        FAILED
    }

    class Severity {
        <<enumeration>>
        LOW
        MEDIUM
        HIGH
    }

    %% ==================== HARDWARE / EDGE LAYER ====================
    class ESP32Device {
        -String deviceId
        -String deviceName
        -String macAddress
        -bool isConnected
        +initialize() bool
        +testSensorConnections() bool
        +collectData() List~SensorReading~
        +sendReadings(List~SensorReading~) bool
        +reportSensorFault(String sensorName) void
    }

    class GPIO {
        -int pinNumber
        -String mode
        +initializePin() void
        +readDigital() float
        +readAnalog() float
    }

    class Sensor {
        <<abstract>>
        #String sensorId
        #String modelName
        #bool isConnected
        +testConnection() bool
        +readValue()* float
    }

    class DHT11Sensor {
        -float temperature
        -float humidity
        +readValue() float
        +readTemperature() float
        +readHumidity() float
    }

    class TEMT6000Sensor {
        -float lightIntensity
        +readValue() float
        +readLightLux() float
    }

    %% ==================== DOMAIN MODELS ====================
    class User {
        -UUID userId
        -String name
        -String email
        -String devicePushToken
    }

    class SensorReading {
        -UUID readingId
        -String deviceId
        -SensorType type
        -float value
        -String unit
        -DateTime timestamp
        -ReadingState state
        -SyncStatus syncStatus
        +validate() bool
        +markAsPending() void
    }

    class AlertThreshold {
        -UUID thresholdId
        -String deviceId
        -SensorType metricType
        -float minValue
        -float maxValue
        -bool isEnabled
        +isExceeded(float value) bool
        +validateRange() bool
    }

    class Violation {
        -UUID violationId
        -SensorType metricType
        -float recordedValue
        -float thresholdLimit
        -Severity severity
        +classifySeverity() Severity
    }

    class Alert {
        -UUID alertId
        -String deviceId
        -String message
        -Severity highestSeverity
        -DateTime createdAt
        -bool isAcknowledged
        +combineViolations(List~Violation~) void
    }

    %% ==================== BACKEND SERVICES ====================
    class DataReceiver {
        +receiveReadings(String deviceId, List~SensorReading~) bool
        +validateReadings(List~SensorReading~) bool
        +syncToDatabase(List~SensorReading~) bool
        +retryPendingSave(SensorReading) bool
    }

    class AlertEngine {
        +evaluateReadings(List~SensorReading~) Alert
        +loadThresholds(String deviceId) List~AlertThreshold~
        +hasExistingAlert(String deviceId, SensorType) bool
        +sortViolationsBySeverity(List~Violation~) List~Violation~
    }

    class QueryService {
        +getCurrentReadings(String deviceId) List~SensorReading~
        +getHistoricalReadings(String deviceId, DateTime start, DateTime end) List~SensorReading~
        +getAlerts(String deviceId) List~Alert~
    }

    class ConfigurationManager {
        +scanDevices() List~ESP32Device~
        +connectDevice(String deviceId) bool
        +addDevice(ESP32Device) void
        +editDevice(ESP32Device) void
        +removeDevice(String deviceId) void
        +getThresholds(String deviceId) List~AlertThreshold~
        +updateThreshold(AlertThreshold) bool
    }

    class NotificationService {
        +sendPushNotification(User, Alert) bool
    }

    %% ==================== PRESENTATION LAYER ====================
    class MobileAppUI {
        +displayCurrentReadings(List~SensorReading~) void
        +displayHistoricalChart(List~SensorReading~) void
        +displayAlerts(List~Alert~) void
        +showConnectionStatus(bool status) void
        +configureThresholdForm(AlertThreshold) void
    }

    %% ==================== RELATIONSHIPS ====================
    %% Inheritance
    Sensor <|-- DHT11Sensor
    Sensor <|-- TEMT6000Sensor

    %% Hardware Aggregation, Composition & Association
    ESP32Device "1" o-- "1..*" Sensor : integrates
    ESP32Device "1" *-- "1..*" GPIO : controls
    Sensor "1" --> "1" GPIO : communicates via

    %% Domain Ownership & Associations
    User "1" --> "0..*" ESP32Device : manages
    ESP32Device "1" --> "0..*" SensorReading : produces
    ESP32Device "1" *-- "1..*" AlertThreshold : configured with
    Alert "1" o-- "1..*" Violation : aggregates
    ESP32Device "1" --> "0..*" Alert : triggers

    %% Enum Dependencies
    SensorReading ..> SensorType
    SensorReading ..> ReadingState
    SensorReading ..> SyncStatus
    AlertThreshold ..> SensorType
    Violation ..> Severity
    Alert ..> Severity

    %% Service Dependencies
    ESP32Device --> DataReceiver : sends telemetry
    DataReceiver --> AlertEngine : forwards valid readings
    AlertEngine --> NotificationService : requests push alert
    NotificationService --> User : notifies
    NotificationService ..> AlertEngine : gets alert
    MobileAppUI --> QueryService : requests readings & alerts
    MobileAppUI --> ConfigurationManager : manages devices & thresholds
```
