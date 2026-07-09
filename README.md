# rstudio-test-repo

repo2docker の RStudio Server インストール(最新安定版の自動解決 / `rstudio.yml` によるバージョン指定)を試すための最小リポジトリです。

## 内容

- `runtime.txt` — R 4.2 + CRAN スナップショット 2022-06-23 を指定
- `rstudio.yml` はあえて置いていないため、**最新安定版の RStudio Server** がインストールされます

## バージョンを固定したい場合

リポジトリ直下に `rstudio.yml` を置きます:

```yaml
version: 2024.04.2+764
# sha256: <64桁hex>   # 任意。指定時のみ検証される
```

利用可能なバージョンは [Posit の過去バージョン一覧](https://docs.posit.co/previous-versions/rstudio/) を参照してください。

このリポジトリでは [`pinned-rstudio` ブランチ](../../tree/pinned-rstudio) が上記の `rstudio.yml` を定義した例になっています。ブランチを指定してビルドするには `--ref` を付けます:

```bash
docker run --rm -it \
  -v /var/run/docker.sock:/var/run/docker.sock \
  yacchin1205/repo2docker:feature_rstudio-latest \
  jupyter-repo2docker \
    --Repo2Docker.platform=linux/amd64 \
    --user-id 1000 --user-name jovyan \
    --ref pinned-rstudio \
    https://github.com/yacchin1205/rstudio-test-repo
```

main(最新安定版)では About 画面に最新バージョンが、`pinned-rstudio` では「2024.04.2 Build 764」が表示されるはずです。

## 使い方

```bash
docker run --rm -it \
  -v /var/run/docker.sock:/var/run/docker.sock \
  yacchin1205/repo2docker:feature_rstudio-latest \
  jupyter-repo2docker \
    --Repo2Docker.platform=linux/amd64 \
    --user-id 1000 --user-name jovyan \
    https://github.com/yacchin1205/rstudio-test-repo
```

表示された URL をブラウザで開き、Launcher の RStudio アイコンをクリック。
Help → About RStudio でインストールされたバージョンを確認できます。
