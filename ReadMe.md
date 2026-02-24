# fsd-gen-action
This github action builds [FileDescriptorSet](https://github.com/protocolbuffers/protobuf/blob/main/src/google/protobuf/descriptor.proto) for a given set of protocol buffer definition files. Developed for the requirement of a personal project.

# Usage
```yaml
- uses: vanshitkumar/fsd-gen-action@v1
  with:
    proto_path: proto
    output_file: descriptor.pb
    protoc_version: 29.6
```