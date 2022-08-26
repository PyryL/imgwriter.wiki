<!-- Copyright (c) 2022 Pyry Lahtinen -->

# Commands of the CLI
```
usage: cli.py [-h] [-i] [-e] [-s] [-m] [-t TEXT | -f PATH] [-p | -o PATH] image

Store data inside images
Copyright (c) 2022 Pyry Lahtinen
https://github.com/PyryL/imgwriter
For legal purposes only.

positional arguments:
  image       The image containing data

options:
  -h, --help  show this help message and exit
  -i          Overwrite the original image (with -t and -f)
  -e          Add imgwriter to image's exif data (with -t and -f)
  -s          Silent mode
  -m          Machine readable mode
  -t TEXT     Store text inside the image
  -f PATH     Store contents of file inside the image
  -p          Print the image content to terminal
  -o PATH     Save the image content to file
```



# Using CLI programmatically

You can use `cli.py` programmatically. In that situation it is recommended to pass the `-m` argument in order to activate machine-readable output mode. The outputs are then in JSON format with the following schema.

### Success schema
When the process is successful, the printed output consists of two varying keys:
```
{"success": true, "path": <FILEPATH>, "payload": <PAYLOAD>, "base64": <BOOLEAN>}
```
Key `success` is always there with boolean value `true`.

When process was writing data, key `path` contains the path of the output file (string). This key also contains the path of the output file when the reading process was set to output the payload to a file.

If the reading process is set to print the payload, the value of key `payload` contains the payload. If the payload is not utf-8 decodable, it is represented as base64 encoded string and the key `base64` is set to `true` (otherwise not present).


### Error schema
When error occures, the printed output consists of two keys:
```
{"error": <ERRORCODE>, "description": <DESCRIPTION>}
```
Error description is a string containing some information about the error. It is less or more user-displayable.

Error code is an integer identifying the error. The same code is also returned as an exit code of the process.

| Error code | Description |
| -- | -- |
| 1 | Neither read nor write options provided. Pass -t, -f, -p or -o, or --help to learn more. |
| 2 | File '&lt;FILEPATH&gt;' not found |
| 3 | The default Python-generated error description of an unknown error |