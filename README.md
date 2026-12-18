# go-flv

[![ci](https://github.com/livekit/go-flv/actions/workflows/ci.yml/badge.svg)](https://github.com/livekit/go-flv/actions/workflows/ci.yml)
[![GoDoc](https://pkg.go.dev/badge/github.com/livekit/go-flv.svg)](https://pkg.go.dev/github.com/livekit/go-flv)
[![license](https://img.shields.io/github/license/livekit/go-flv.svg)](https://github.com/livekit/go-flv/blob/master/LICENSE_1_0.txt)

FLV decoder/encoder library written in Go, forked from [github.com/yutopp/go-flv](https://github.com/yutopp/go-flv). Script data is decoded with [github.com/livekit/go-amf0](https://github.com/livekit/go-amf0).

- [x] decoder
  - [x] header
  - [x] body
  - [x] tags
    - [x] flv
    - [x] audio
    - [x] video
    - [x] data
- [x] encoder
  - [x] header
  - [x] body
  - [x] tags
    - [x] flv
    - [x] audio
    - [x] video
    - [x] data
  
## Installation

```
go get github.com/livekit/go-flv
```

## Examples

- [yutopp/go-flv-examples](https://github.com/yutopp/go-flv-examples)

## License

[Boost Software License - Version 1.0](./LICENSE_1_0.txt)

## References

- [FLV specification](https://rtmp.veriskope.com/pdf/video_file_format_spec_v10.pdf)
  - The FLV File Format
