# S.O.L.I.D Principles

S.O.L.I.D is a framework that guides Object-oriented Programming. It is an acronym that helps developers to create clean code which is easy to understand,change and upscale. We had to make sure we followed these principles so that we are able to achieve a successful project that gives reliable results.
## S: Single Responsibility Principle
Each class needs to have one main role, this can be seen in various parts of the code. The `Buzzer.cpp` and `buzzer_alarm_t.cpp` is a good example. `Buzzer.cpp` takes care of physically switching on and off the pin that the buzzer is connected to.`buzzer_alarm_t.cpp` manages the background thread and the 2-second sleep timer.
## O: Open/Closed Principle
Each class should allow one to extend it without modification. When we added a physical buzzer to this project, we didn't have to go into `stdout_alarm.cpp` and rewrite it, nor did we have to change the core detection logic. We created a new file `buzzer_alarm.cpp` that extended the alarm_t contract. The system is "Open" to adding as many new alarms that are necessary
## L: Liskov Substitution Principle
Each Subclass must be interchangeable with it's Parent class. Here the `alarm_t` class acts as the foundational contract, and the specific alarms (`buzzer_alarm_t`, `stdout_alarm_t`, `brevo_email_alarm_t`) are the interchangeable subclasses.
## I: Integration Segregation Principle
Classes should not be forced to use an interface they do not need. This can be seen in the sensor class, instead of making one giant Sensor class that forces every sensor to have a `get_celsius()`, `get_frame()`, and `get_humidity()` method, the system splits them up. `breadpi_temperature_sensor_t` is only forced to implement `set_celsius_reciever()`. It isn't weighed down by camera-related video frame methods it will never use. 
## D: Dependency Interface Principle
High-level modules should not depend on low-level modules. Both should depend on abstractions. The main application (the high-level module) doesn't explicitly create a buzzer_alarm_t object. Instead, it calls the factory function and receives a generic `std::shared_ptr<alarm_t>`. The main loop only knows about the abstraction (alarm_t), meaning you could completely rewrite the internal low-level logic of the buzzer tomorrow, and the main program wouldn't even notice.