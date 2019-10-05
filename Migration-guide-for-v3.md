Version 3 of the verisure module for Node.js contains some backwards incompatible changes. This guide will help you update your Verisure integration so that it keeps working as expected after you upgrade to v3.

## Breaking changes

### Node versions

The library no longer supports Node.js versions below 8.

### Client API

Due to replacement of the underlying HTTP client, the API have changed slightly. See [axios](https://github.com/axios/axios) for full documentation. Some highlights mentioned below.

- Request option `uri` -> `url`
- Request option `json` -> `data`