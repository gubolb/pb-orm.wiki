Welcome to the pb-orm wiki!

# Added

- [feat: handle deserialization of nil json array without error](https://github.com/tbonnardel/pb-orm/commit/5065ff2a0ad5a561a1a441e421c2684692dd6a4b)

To handle null value in Pocketbase for empty slices in JSON. Related to existing issue in go https://github.com/golang/go/issues/37711