## 🎸 `LtAmpBase`

The LtAmpBase class contains the key, shared methods and configuration options that exist between both the synchronous and asynchronous child classes, which are documented below.

### 🆕 Instantiation

Instead of instantiating LtAmpBase, you should instantiate one of its child-classes: LtAmpSync or LtAmp

### 🔌 Exposed Variables

#### `device`

Instance of `HidDevice` typically set by `connect()`. Can be set externally to any compatible object.

#### `hid_wrapper`

An instance of `HidWrapper` declared for each LtAmpBase-inheriting class, this can be accessed in instances where HidWrapping functionality needs to be altered or customized. LtAmpBase's `self.debug` is passed through to the `HidWrapp`

### ⚙️ Configuration Methods

Both classes inherit the same key setup methods from LtAmpBase

#### `find_amp()`

Returns the first found device (`HidDevice`) or None if none found.

#### `connect()`

Finds the first enumerable amp, opens it (and assigns it to `self.device`), and sets up `_process_input_data` as the amp input callback. If successful, returns `True`, otherwise, raises an error.

#### `disconnect()`

Stops the input thread and closes the `self.device`'s `HidDevice`.

#### `send_message()`

Sends a (potentially multi-packet) protobuf message to the amp (`self.device`)

#### `send_heartbeat()`

> [!IMPORTANT]
> A heartbeat must be sent every 1 second to maintain the connection.

Sends a heartbeat request to the amp.

#### `send_sync_begin()`

In order to begin receiving data from the amp, you should send the `SYNC_BEGIN` request shortly followed by a `SYNC_END` message (0.2-1 second delay will work).

#### `send_sync_end()`

Finalizes the symbolic sync process with the amp.

### 📝 Action Methods

All current action methods (setting/pushing information to an amp) are common between synchronous/asynchronous child-classes.

#### `set_preset(preset_index: int)`

Sets the active preset to the index specified.

#### `set_qa_slots(slots: list)`

Takes a list of integers and sets the footswitch preset quick access slots (list size must be 2!)

#### `audition_preset(preset_json: str)`

Takes a JSON preset string (docs coming soon!) and tells the amp to begin auditioning it.

#### `exit_audition()`

Closes the audition state and returns to previous preset/modal state.

#### `set_usb_gain(gain: float)`

Send a floating point gain value between -15.0 and 15.0 dB which will be configured as the gain value used for USB connections.

## 🫸 `LtAmp`

The LtAmp class (aka LtAmpSync.py) is based on the LtAmpBase class and implements the primary mehtods synchronously.

### 🆕 Instantiation

```
amp = LtAmp(debug=False)
```

### 🔌 Exposed Variables

The LtAmp (synchronous) class has no additional variables not preset in the base class.

### ⚙️ Configuration Methods

All configuration methods are inherited from `LtAmpBase`.

### 📝 Action Methods

All action methods are also inherited from `LtAmpBase`.

### 🔮 Request Methods

#### `request_connection_status()`

Returns `True` or `False` based on whether the current `self.device` is connected.

#### `request_current_preset()`

Returns the current preset index or raises an error.

#### `request_firmware_version()`

Returns the `self.device` amp's firmware's version name or raises an error.

#### `request_qa_slots()`

Returns a list (with size 2) of preset indices or raises error.

#### `request_audition_state()`

Returns a boolean reflecting whether amp is currently auditioning or an error.

#### `request_memory_usage()`

Returns a dictionary with keys "stack" and "heap" containing memory values or raises error.

#### `request_processor_utilization()`

Returns a dictionary with keys "percent", "minPercent", and "maxPercent" floating-point values or raises an error.

#### `request_usb_gain()`

Returns usb gain value between -15.0 and 15.0 or raises error.

#### `request_footswitch_mode()`

Supported by only LT4 amps, footswitch mode is returned or error is raised.

#### `request_product_id()`

Returns a string product name for the connected device or raises an error.

## 🧵 `LtAmpAsync`

### 🆕 Instantiation

```
amp = LtAmpAsync(debug=False)
```

### 💬 Exposed Variables

All `LtAmpBase` variables are inherited with the addition of:

#### `loop`

Returns and can be set to a asyncio event loop

### ⚙️ Configuration Methods

All configuration methods are inherited from `LtAmpBase`.

### 📝 Action Methods

All action methods are also inherited from `LtAmpBase`.

### 🔮 Request Methods

All methods are the same as in `LtAmp` with the modification of being `asyncio` `wait`-ed-`_for` and asynchronous.

## 🌯 `HidWrapper`

A wrapped class for HID USB devices which supports Windows, Linux, and (probably) MacOS.

## 🔌 `HidDevice`

A particular HID USB device which can be opened, written to, and read from.

