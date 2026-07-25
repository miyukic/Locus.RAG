# Locus.RAG

Memory backbone for Locus System — a self-hosted personal AI orchestration platform coordinating Claude, Codex, and Gemini via a RAG pipeline on PostgreSQL/pgvector.

## このリポジトリについて

これは公開用のショーケースリポジトリです。実際の実装・テスト・評価用データは、別の非公開リポジトリで管理しています。

もともとは実装コードを一つのリポジトリでそのまま公開していましたが、コードが想像以上に巨大化し、個人データを含みうるテストデータやベンチマークが実装コードと同じ場所に混在するようになりました。その結果、公開すべきでない内容を見落として一度公開してしまう事故が起きたため、本体は非公開にし、こちらを公開の窓口として立て直しています。

## 現在のモジュール構成

![現在のモジュール構成](./module-map.svg)

| モジュール | 役割 |
|---|---|
| `Locus.Core` | 埋め込み・検索・保存の共有ロジック |
| `Locus.Cli` | search/ingest/context等のCLIコマンド |
| `Locus.Api` | REST + MCP（読み取り専用API） |
| `Locus.Tests` | 単体テスト |
| `benchmarks/` | 検索精度の評価用ベンチマーク（個人データが混在しやすい領域） |

## 今後の予定

個人データと無関係な、汎用的なアルゴリズム部分（検索ロジックなど）だけをモジュール単位で選び、VOICEVOXのような完成度のショーケースとして少しずつ公開していく予定です。

## 関連記事（Zenn）

- [AIに記憶を持たせる：Locus Systemの目標と現在の仕組み](https://zenn.dev/yumeno/articles/locus-system-overview)
- [個人用RAGを勘で改良するのをやめた：bge-m3移行と38問の検索テスト](https://zenn.dev/yumeno/articles/personal-rag-bge-m3-evaluation)

## License

TBD.
