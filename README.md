# Locus.RAG

Memory backbone for Locus System — a self-hosted personal AI orchestration platform coordinating Claude, Codex, and Gemini via a RAG pipeline on PostgreSQL/pgvector.

## このリポジトリについて

これは公開用のショーケースリポジトリです。実際の実装・テスト・評価データは、別の非公開リポジトリで管理しています。

もともとは実装コード全体を一つのリポジトリで公開していましたが、想像していた以上に規模が大きくなりました。役割ごとにモジュールが増え続け、一枚岩のまま管理・公開するのは難しくなってきたため、本体は非公開にし、こちらを新しい公開の窓口としています。

## 現在のモジュール構成

![現在のモジュール構成](./module-map.svg)

| モジュール | 役割 |
|---|---|
| `Locus.Core` | 埋め込み・検索・保存の共有ロジック |
| `Locus.Cli` | search/ingest/context等のCLIコマンド |
| `Locus.Api` | REST + MCP（読み取り専用API） |
| `Locus.Tests` | 単体テスト |
| `benchmarks/` | 検索精度の評価用ベンチマーク |

## 今後の予定

汎用的なアルゴリズム部分（検索ロジックなど）をモジュール単位で選び、少しずつ公開していく予定です。

## 関連記事（Zenn）

- [AIに記憶を持たせる：Locus Systemの目標と現在の仕組み](https://zenn.dev/yumeno/articles/locus-system-overview)
- [個人用RAGを勘で改良するのをやめた：bge-m3移行と38問の検索テスト](https://zenn.dev/yumeno/articles/personal-rag-bge-m3-evaluation)

## License

TBD.
