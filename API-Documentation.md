# API Routes

## Root route ("/")
- Navigate to the root route to check if FastAPI has been setup correctly
- **Response:**
```json
{
    "message": "Welcome to the Smart Home API!"
}
```

## Device info route ("/device_info")
- Navigate to ``/device_info`` to retrieve the JSON of all simulated smart home devices.
- The response includes details like device ID, name, status, connection status, IP address, and other relevant properties.

## Change device Status ("/device/{id}/status")
- Sending a ``POST`` request to this API randomly changes the specified status of a device.
- The function ``changeDeviceStatus`` in ``devices_json.py`` handles this behavior.
- **Request:**
```shell
POST /device/{id}/status
```
- **Response Example:**
```json
{
    "success": "Changed Status to on."
}
```