# Windows

1. Open Git Bash

2. Build the `chris01b/asterisk` docker image
```bash
cd build
make build
```

3. Compose `chris01b/asterisk` and `asterisk-ai-bridge`
```bash
cd .. # back to GPT-4o-oIP
cd compose
make init
```