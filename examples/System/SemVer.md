[サンプル集トップ](../index.md) > [System](./index.md) > SemVer ｜ [仕様リファレンスへ戻る](../../docs/System/SemVer.md)

# SemVer コード例

`dotrs::System::SemVer` の生成、プレリリース・ビルドメタデータの付与、SemVer 2.0.0 順序比較、および後方互換性判定のサンプル集です。

## new
[仕様を見る](../../docs/System/SemVer.md#new)

```rust
use dotrs::prelude::*;

fn create_semver() {
    const BASE: SemVer = SemVer::new(1, 4, 2);
    Console::write_line(&format!("version = {BASE}")); // "1.4.2"
}
```

## with_pre_release
[仕様を見る](../../docs/System/SemVer.md#with_pre_release)

```rust
use dotrs::prelude::*;

fn attach_pre_release() {
    if let Some(sv) = SemVer::new(2, 0, 0).with_pre_release("rc.1") {
        Console::write_line(&format!("prerelease = {sv}")); // "2.0.0-rc.1"
    }

    // 数値のみの識別子に先行ゼロがある場合は None
    if SemVer::new(2, 0, 0).with_pre_release("01").is_none() {
        Console::write_line("先行ゼロを含む数値識別子は拒否されました");
    }
}
```

## with_build_metadata
[仕様を見る](../../docs/System/SemVer.md#with_build_metadata)

```rust
use dotrs::prelude::*;

fn attach_build_metadata() {
    if let Some(sv) = SemVer::new(1, 2, 3).with_build_metadata("build.001") {
        Console::write_line(&format!("with build = {sv}")); // "1.2.3+build.001"
    }
}
```

## major
[仕様を見る](../../docs/System/SemVer.md#major)

```rust
use dotrs::prelude::*;

fn read_major() {
    let sv = SemVer::new(3, 1, 4);
    Console::write_line(&format!("major = {}", sv.major())); // 3
}
```

## minor
[仕様を見る](../../docs/System/SemVer.md#minor)

```rust
use dotrs::prelude::*;

fn read_minor() {
    let sv = SemVer::new(3, 1, 4);
    Console::write_line(&format!("minor = {}", sv.minor())); // 1
}
```

## patch
[仕様を見る](../../docs/System/SemVer.md#patch)

```rust
use dotrs::prelude::*;

fn read_patch() {
    let sv = SemVer::new(3, 1, 4);
    Console::write_line(&format!("patch = {}", sv.patch())); // 4
}
```

## pre_release
[仕様を見る](../../docs/System/SemVer.md#pre_release)

```rust
use dotrs::prelude::*;

fn inspect_pre_release() {
    if let Some(sv) = SemVer::try_parse("1.0.0-beta.2") {
        match sv.pre_release() {
            Some(pre) => Console::write_line(&format!("pre_release = {pre}")), // "beta.2"
            None => Console::write_line("通常リリース"),
        }
    }
}
```

## build_metadata
[仕様を見る](../../docs/System/SemVer.md#build_metadata)

```rust
use dotrs::prelude::*;

fn inspect_build_metadata() {
    if let Some(sv) = SemVer::try_parse("1.2.3+sha.5114f85") {
        if let Some(meta) = sv.build_metadata() {
            Console::write_line(&format!("build_metadata = {meta}"));
        }
    }
}
```

## is_prerelease
[仕様を見る](../../docs/System/SemVer.md#is_prerelease)

```rust
use dotrs::prelude::*;

fn check_prerelease() {
    if let (Some(pre), Some(rel)) = (
        SemVer::try_parse("1.0.0-alpha.1"),
        SemVer::try_parse("1.0.0"),
    ) {
        Console::write_line(&format!(
            "pre={}, rel={}",
            pre.is_prerelease(),
            rel.is_prerelease()
        ));
    }
}
```

## is_compatible_with
[仕様を見る](../../docs/System/SemVer.md#is_compatible_with)

```rust
use dotrs::prelude::*;

fn check_compatibility() {
    if let (Some(req_1), Some(cand_1), Some(cand_2), Some(req_0), Some(cand_0)) = (
        SemVer::try_parse("1.2.0"),
        SemVer::try_parse("1.5.0"),
        SemVer::try_parse("2.0.0"),
        SemVer::try_parse("0.2.0"),
        SemVer::try_parse("0.2.5"),
    ) {
        let ok_1 = cand_1.is_compatible_with(&req_1); // true
        let ng_2 = cand_2.is_compatible_with(&req_1); // false (メジャー変更)
        let ok_0 = cand_0.is_compatible_with(&req_0); // true (0.2.x 内)
        Console::write_line(&format!("1.5.0={ok_1}, 2.0.0={ng_2}, 0.2.5={ok_0}"));
    }
}
```

## exact_eq
[仕様を見る](../../docs/System/SemVer.md#exact_eq)

```rust
use dotrs::prelude::*;

fn compare_with_build_metadata() {
    if let (Some(a), Some(b)) = (
        SemVer::try_parse("1.2.3+build.001"),
        SemVer::try_parse("1.2.3+build.002"),
    ) {
        // SemVer 2.0.0 では == はビルドメタデータを無視するため true
        let semver_eq = a == b;
        // exact_eq はビルドメタデータまで比較するため false
        let full_eq = a.exact_eq(&b);
        Console::write_line(&format!("semver_eq={semver_eq}, exact_eq={full_eq}"));
    }
}
```

## parse
[仕様を見る](../../docs/System/SemVer.md#parse)

```rust
use dotrs::System::VersionParseError;
use dotrs::prelude::*;

fn parse_and_order() -> Result<(), VersionParseError> {
    let alpha = SemVer::parse("1.0.0-alpha.1")?;
    let beta_2 = SemVer::parse("1.0.0-beta.2")?;
    let beta_11 = "1.0.0-beta.11".parse::<SemVer>()?;
    let release = SemVer::parse("1.0.0")?;

    if alpha < beta_2 && beta_2 < beta_11 && beta_11 < release {
        Console::write_line("SemVer 2.0.0 優先順位で昇順に並んでいます");
    }
    Ok(())
}
```

## try_parse
[仕様を見る](../../docs/System/SemVer.md#try_parse)

```rust
use dotrs::prelude::*;

fn try_parse_samples() {
    for raw in ["1.0.0", "01.0.0", "1.0.0-alpha.1+exp.sha", "1.0"] {
        match SemVer::try_parse(raw) {
            Some(sv) => Console::write_line(&format!("OK: {sv}")),
            None => Console::write_line(&format!("NG: {raw}")),
        }
    }
}
```
