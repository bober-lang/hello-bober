# hello-bober

An example of a [Bober](https://github.com/bober-lang/bober) package that is published from CI.

```sh
bober pkg add @lab.bober-lang.dev/hello-bober
```

```bober
import { hello } from "@lab.bober-lang.dev/hello-bober"

function main() {
	print(hello("Bober"))
}
```

To publish a version, push its tag, such as `v0.1.0`. [CI](.github/workflows/ci.yml) tests it, then signs it with the key in the secret `BOBER_KEY`.
