## Prerequisites
Install Arduino Sketch if it is not already installed:
- [Arduino Sketch](https://www.arduino.cc/en/Main/Software) - Any version, preferably the latest.

## Installation
1. Clone the repository or download as zip.
```console
git clone https://github.com/IanEscober/WasteMan-Driver.git
```
2. Open up Arduino Sketch and navigate to `Sketch > Include Library > Add .ZIP Library`. Select the zip file in the root of the directory `WasteMan-Driver-Libs.zip`.
3. Navigate to where Arduino libraries are installed, usually `C:\Users\{user}\Documents\Arduino\libraries` and open the `Secrets.h` file from the `WasteMan-Driver-Libs` folder.
4. Edit the `Secrets.h` file with your values and save it. Below is a sample configuration:
```c
struct Secrets {
    const char* APN = "my_telecom_apn";
    const char* BROKER_HOST= "my_broker_host";
    const int BROKER_PORT= 1234;
    const char* BROKER_USERNAME= "my_broker_username";
    const char* BROKER_PASSWORD= "my_broker_password";
};
```
5. Verify the sketches and upload to your respective Arduino boards.