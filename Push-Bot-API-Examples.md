# API Examples #

An **API** (application program interface) is a set of routines, protocols, and tools for building software applications. The **API** specifies how software components should interact. This page contains examples of common operations used to control the Push Bot. In order to understand the **API**, let's first get familiar with the hardware components that will be used.

## Hardware Components ##
Component | Description
--- | --- 
Left drive motor | The motor for the left drive wheel
Right drive motor | The motor for the right drive wheel
Left drive encoder | Keeps track of the number of times the left drive motor has turned
Right drive encoder | Keeps track of the number of times the right drive motor has turned

## Common **API** Examples ##

### Move Forward ###
```java
// Move forward.
set_drive_power(1.0f, 1.0f);
```

### Move Backward ###
```java
set_drive_power(-1.0f, -1.0f);
```

### Turn Left ###
```java
// Start the right drive wheel motor at full power forward and
// set the left drive wheel motor at full power in the opposite direction.
set_drive_power(-1.0f, 1.0f);
```

### Turn Right ###
```java
// Start the left drive wheel motor at full power forward and
// set the right drive wheel motor at full power in the opposite direction.
set_drive_power(1.0f, -1.0f);
```

### Stop ###
```java
// Stop the motors.
set_drive_power(0.0f, 0.0f);
```

### Check to see if robot drive motors have turned the specified number of times ###
```java
if (have_drive_encoders_reached(2880,2880)) {
    // Reset the drive encoders (stop keeping track of the number of times the motors have turned)
    reset_drive_encoders();
    // Stop the motors.
    set_drive_power(0.0f, 0.0f);
}
```

### Check to see if left drive motor has turned the specified number of times ###
```java
if (has_left_drive_encoder_reached(2880)) {
    // Reset the left drive encoder (stop keeping track of the number of times the motor has turned)
    reset_left_drive_encoder();
    // Stop the left drive motor
    set_drive_power(0.0f, 0.0f);
}
```

### Check to see if right drive motor has turned the specified number of times ###
```java
if (has_right_drive_encoder_reached(2880)) {
    // Reset the right drive encoder (stop keeping track of the number of times the motor has turned)
    reset_right_drive_encoder();
    // Stop the left drive motor
    set_drive_power(0.0f, 0.0f);
}
```


