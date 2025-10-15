# Server Configuration (nginx-style)

Our server uses a configuration file syntax inspired by nginx.
The configuration is built from **directives**, which are organized into **blocks** (also called contexts).

## Main Blocks

- `server`: Defines a virtual server to handle requests.
- `location`: Defines how to process requests for specific URIs.
    A `location` block lives inside a `server` block.

## Directives

Here is a list of all supported directives, their arguments, and the context in
which they can be used.

| Directive                                    | Context              | Brief Description                            |
| -------------------------------------------- | -------------------- | -------------------------------------------- |
| [`listen`](directive_listen)           | `server`             | Specifies the port and address to listen on. |
| [`server_name`](directive_server_name) | `server`             | Sets the names of the virtual server.        |
| [`root`](directive_root)               | `server`, `location` | Sets the root directory for requests.        |
| [`index`](directive_index)             | `location`           | ---                                          |
| [`upload_path`](directive_upload_path) | `location` | Sets the upload directory for incoming file requests. |
| [`upload_file_size`](directive_upload_file_size) | `server` | Defines the maximum allowed upload size in MiB. |
