Go back [Home](https://github.com/ERNICommunity/arduino-blink/wiki) - Go back to the previous step: [Project Repository and Workspace Preparations](https://github.com/ERNICommunity/arduino-blink/wiki/Project-Repository-and-Workspace-Preparations)
***
With the just cloned skeletton project you get an empty Sketch with the typical Arduino stub functions setup() and loop() and the Timer library component ready to use:

![blink-skel-app](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/blink-skel-app.png)

You have to add some functionality to the Blink Sketch now.
The following class diagram depicts the application design:

![blink-skel-app](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/blink-app.png)

You have to add some functionality to the Blink Sketch now.
The following class diagram depicts the application design:

The following steps describe the work to be done, details about how to proceed you will find in the next subchapter Implement the Sketch.

* add the Event Processing function toggleLed() as seen in the previous example (Hands-on: Blink based on Arduino IDE examples)
* declare a blinkTimer instance variable (optional, this might be kept anonymous for the sketch; on creation of a Timer object, this will automatically attach itself to the TimerContext's list of Timer objects)
* define the interval time BLINK_TIME_MILLIS
* define and implement a BlinkTimerAdapter implementing the TimerAdapter interface
  * let the timeExpired() method call the toggleLed() function
* in the setup() function:
  * set the LED_BUILTIN pin (Arduino pin 13) to be an OUTPUT
  * instantiate a Timer object, inject an anonymous BlinkTimerAdapter object
* in the loop() function:
  * trigger the handleTick() method of the TimerContext

# Implement the Sketch
In the Eclipse IDE open the file arduino_blink.cpp, this is our Blink Sketch where we add our code.
* let's start with including the Timer library dependencies, add the following three lines just after the existing #include line.

        #include "Timer.h"
        #include "TimerAdapter.h"
        #include "TimerContext.h"

* copy the Event Processing function:

        void toggleLed(int ledPin)
        {
          bool isLedOn = digitalRead(ledPin);
          digitalWrite(ledPin, !isLedOn);
        }

* declare a blinkTimer instance variable (optional):

        Timer* blinkTimer;

* define the interval time

        const unsigned int BLINK_TIME_MILLIS = 500;

* define and implement the Timer Event callback adapter, calling the Event Processing function:

        class BlinkTimerAdapter : public TimerAdapter
        {
        public:
          void timeExpired()
          {
            toggleLed(LED_BUILTIN);
          }
        };

* in the setup() function (this gets called once after startup):
  * configure the Led pin as output (LED_BUILTIN is an Arduino built-in constant)
  * instantiate a Timer object, inject an anonymous BlinkTimerAdapter object, make the Timer recurring and set the interval

          void setup()
          {
            pinMode(LED_BUILTIN, OUTPUT);
            blinkTimer = new Timer(new BlinkTimerAdapter(), Timer:: IS_RECURRING, BLINK_TIME_MILLIS);
          }

* in the loop function (this gets repeatedly called forever right after `setup()` has finished):
  * trigger the scheduler by calling the `yield()` function:

          void loop()
          {
            yield();
          }

Please find the example Sketch source implementation here: 
[example/src/arduino_blink.cpp](https://github.com/ERNICommunity/arduino-blink/blob/example/src/arduino_blink.cpp)

# Make the Timer Interval controllable 
The Blink with Timer example shall be enhanced.
The interval of the timer shall be controlled by certain characters received on the serial interface via a new BlinkTimerControl class:

* beside the toggleLed() action, the time expired event also triggers the timer interval control process
* after each timer expired event, the timer shall be restarted with the new interval, if changed
* the interval can be altered by certain received characters on the serial interface:
  * on an 'i', the timer interval shall be incremented
  * on a 'd', the timer interval shall be decremented

![blink-skel-app](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/blink-app-time-ctrl.png)

Copy the class files BlinkTimerControl.{h|cpp} from here:
* [example2/src/BlinkTimerControl.cpp](https://github.com/ERNICommunity/arduino-blink/blob/example2/src/BlinkTimerControl.cpp)
* [example2/src/BlinkTimerControl.h](https://github.com/ERNICommunity/arduino-blink/blob/example2/src/BlinkTimerControl.h)

.. into the folder `C:\git\arduino-projects\arduino-blink\src`

In the Eclipse IDE select the arduino_blink project and press <F5>. This will refresh the source file list in the project tree and the new class will appear.

In the Blink Sketch file arduino_blink.cpp, add the following code fragments:
* start adding the BlinkTimerControl dependency inclusion:

        #include "BlinkTimerControl.h"

* go ahead with adding the global variable definition for the BlinkTimerControl object instance:

        // global variable definition
        BlinkTimerControl* blinkTimerControl = 0;

* within the existing BlinkTimerAdapter timeExpired() method, add the following call out after the one for toggleLed():

        if (0 != blinkTimerControl)
        {
          blinkTimerControl->timeExpired();
        }

* insert the new function serialEvent():

        /*
          SerialEvent occurs whenever a new data comes in the
          hardware serial RX. This routine is run between each
          time loop() runs, so using delay inside loop can delay
          response. Multiple bytes of data may be available.
         */
        void serialEvent()
        {
          while (Serial.available())
          {
            // get the new byte:
            char inChar = ( char)Serial.read();
            if ('d' == inChar)
            {
              blinkTimerControl->decrementBlinkTime();
            }
            else if ('i' == inChar)
            {
              blinkTimerControl->incrementBlinkTime();
            }
          }
        }

* replace the existing setup() function implementation by the following one:

        void setup()
        {
          pinMode(LED_BUILTIN, OUTPUT);
          Serial.begin(115200);
          BlinkTimerAdapter* blinkTimerAdapter = new BlinkTimerAdapter ();
          blinkTimerControl = new BlinkTimerControl(blinkTimerAdapter, BLINK_TIME_MILLIS);
          //blinkTimer = new Timer(new BlinkTimerAdapter(), Timer::IS_RECURRING, BLINK_TIME_MILLIS);
        }

Please find the example code with the controllable Timer: [example2/src/arduino_blink.cpp](https://github.com/ERNICommunity/arduino-blink/blob/example2/src/arduino_blink.cpp)

***
Go to [Top](https://github.com/ERNICommunity/arduino-blink/wiki/Application-Design) - Go back [Home](https://github.com/ERNICommunity/arduino-blink/wiki) - Go back to the previous step: [Project Repository and Workspace Preparations](https://github.com/ERNICommunity/arduino-blink/wiki/Project-Repository-and-Workspace-Preparations)
