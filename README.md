# renovate-config

@masutaka が個人的に使用する、[Renovate の共有 preset](https://docs.renovatebot.com/config-presets/)

## 使い方

各リポジトリの `.github/renovate.jsonc` で preset を読み込み、そのリポジトリに固有のルールだけを書く。

```jsonc
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>masutaka/renovate-config"],
  "schedule": ["* * 16 * *"]
}
```

main ブランチの [default.json](./default.json) が読み込まれるため、変更はこの preset を使うすべてのリポジトリに反映される。

## 検証

```sh
npx --yes --package renovate -- renovate-config-validator --strict --no-global default.json
```
