# FAQ

1. How to reduce the output XML size?

    ```bash
    scram /path/to/input/files --no-indent | gzip > output_file.gz
    ```
    The file compression produces up to 50x smaller file.
    The compressed output can be read by XML processing tools directly (e.g., ``libxml``).
    You can supply compressed XML input files to ``scram`` directly as well.
