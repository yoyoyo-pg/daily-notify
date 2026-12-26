# daily-notify（アーカイブ）

> [!WARNING]
> このリポジトリは現在アーカイブされています。コードの更新や運用は終了しており、保守・サポート・新規機能追加は行われません。

## 概要

毎朝Discordへ天気、Googleカレンダー、ニュースを通知するために開発されたPythonスクリプトです。GitHub Actionsで定期実行する構成でした。

過去に運用された主な通知は次のとおりです。

- ジョージ（朝通知）
- ショーンK（夜通知）
- 厚切りジェイソン（イベント通知）
- さかなクン（技術ニュース通知）

## アーカイブ時の状態

- 定期通知ワークフローは停止・無効化済みです。
- 外部APIやWebhookなどの運用連携は継続されません。
- Issueはクローズ済みです。
- ソースコードや設定は過去の記録として残しています。

## 技術構成（参考）

- Python 3.11+
- Discord Webhook（requests）
- Google Calendar API（OAuth2 refresh token）
- Notion API
- wttr.in JSON API
- Connpass API
- feedparser
- GitHub Actions
