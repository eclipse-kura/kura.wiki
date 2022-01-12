Kura passwords are encrypted with sha256 and encoded in base64 format.

Here is an example of how to do it in linux shell:

```bash
echo -ne $(printf "admin" | sha256sum | awk '{print }' | sed -e 's|..|\\x&|g') | base64
```