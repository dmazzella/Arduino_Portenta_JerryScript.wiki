Welcome to the Arduino_Portenta_JerryScript wiki!


```c++
#include "Arduino.h"
#include "mbed.h"

#include "Arduino_Portenta_JerryScript.h"

REDIRECT_STDOUT_TO(Serial);


void setup() {
  /* Initialize Serial */
  Serial.begin(115200);

  /* Wait Serial */
  while (!Serial) {}

  printf("Mbed OS API: %d.%d.%d\n", MBED_MAJOR_VERSION, MBED_MINOR_VERSION, MBED_PATCH_VERSION);
  printf("JerryScript API: %d.%d.%d\n", JERRY_API_MAJOR_VERSION, JERRY_API_MINOR_VERSION, JERRY_API_PATCH_VERSION);

  /* Initialize engine */
  jerry_init (JERRY_INIT_EMPTY);

  /* Set log level */
  jerry_log_set_level (JERRY_LOG_LEVEL_DEBUG);

  /* Register the print function in the global object */
  jerryx_register_global ("print", jerryx_handler_print);

  /* Register the HIGH in the global object */
  jerryxx_register_global_property("HIGH", jerry_number (HIGH), true);

  /* Register the LOW in the global object */
  jerryxx_register_global_property("LOW", jerry_number (LOW), true);

  /* Register the INPUT in the global object */
  jerryxx_register_global_property("INPUT", jerry_number (INPUT), true);

  /* Register the OUTPUT in the global object */
  jerryxx_register_global_property("OUTPUT", jerry_number (OUTPUT), true);  

  /* Register the INPUT_PULLUP in the global object */
  jerryxx_register_global_property("INPUT_PULLUP", jerry_number (INPUT_PULLUP), true);  

  /* Register the INPUT_PULLDOWN in the global object */
  jerryxx_register_global_property("INPUT_PULLDOWN", jerry_number (INPUT_PULLDOWN), true);  

  /* Register the pinMode function in the global object */
  jerryx_register_global ("pinMode", js_pin_mode);

  /* Register the digitalWrite function in the global object */
  jerryx_register_global ("digitalWrite", js_digital_write);

  /* Register the digitalRead function in the global object */
  jerryx_register_global ("digitalRead", js_digital_read);
  
  /* Register the delay function in the global object */
  jerryx_register_global ("delay", js_delay);

  jerryx_repl("js> ");

  /* Cleanup engine */
  jerry_cleanup ();
}

void loop() {
  delay(1000);
}
```