# Light Controller

A Python script for controlling a Tuya-based smart light.

## Installation

1.  Install the required Python packages:

    ```bash
    pip install -r requirements.txt
    ```

## Configuration

1.  Create a `.env` file in the root of the project with the following content:

    ```
    ID=<your_device_id>
    IP=<your_device_ip>
    LOCAL_KEY=<your_device_local_key>
    VERSION=<your_device_version>
    ```

    Replace the values with your device's information.

## Usage

The `light` script can be used to control the light.

*   Turn the light on:

    ```bash
    ./light on
    ```

*   Turn the light off:

    ```bash
    ./light off
    ```

*   Get the light's status:

    ```bash
    ./light status
    ```

*   Set the color temperature:

    ```bash
    ./light temperature <warm/neutral/cold>
    ```
