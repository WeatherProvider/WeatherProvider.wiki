You will need to set up environment variables for WeatherProvider to function.

As of 0.3.0, you only have one to set up,

| Name | Purpose | Example |
|----|----|----|
|`NWS_AGENT_CONTACT` | National Weather Service's API user agent | `email@example.com` |

Note, if you do not have a valid configuration, WeatherProvider will throw a runtime error **and crash**. Misconfigurations will halt the program.