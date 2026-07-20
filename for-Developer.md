Windows-versioned uv is necessary for test/build sdvx_helper v2.  
Please refer to following: https://docs.astral.sh/uv/getting-started/installation/#__tabbed_1_2

# Clone this project
```bash
git clone https://github.com/dj-kata/sdvx_helper
cd sdvx_helper
```

# Prepare .env file
```bash
cp .env.sample .env
```
**Plesase modify `WUV` to your window-versioned uv path.**

# Run main application
```bash
make test
```

# Run DB editor
```bash
make edit
```

# Build
```bash
make
```