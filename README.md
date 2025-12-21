# 🚀 Github Action Cleaner

Clean disk space on Gihtub runners by removing big? unused tools, SDK's? browsers.

## Usage


```yaml
steps:
  - uses: SerhiiK/gha-cleaner
    with:
      remove-browsers: "true"
      remove-languages: "true"
      remove-tools: "true"
```
