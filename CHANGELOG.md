# Changelog

Aster Protocol の利用者に影響する変更を記録します。

形式は Keep a Changelog を参考にし、Version は Semantic Versioning に従います。

## Unreleased

### Added

- Text Channel内の共有予定タスク（ガント表示）の取得・作成・更新・削除のREST契約

- Email Addressの所有確認（`POST /auth/email/verification`、`POST /auth/email/verify`）の契約
- Password再設定（`POST /auth/password/reset-request`、`POST /auth/password/reset`）の契約
- Google Identityをサインイン中のAccountへLinkする`POST /auth/google/link`と、Link用の`POST /auth/google/authorize`
- 認証方法のLinkを解除する`DELETE /users/@me/authentication-methods/{method}`
- AttachmentのUpload Intent、Finalize、権限付きDownload契約
- Web/Tauriが署名URLを安全に取得するAttachment Download Intent契約
- Messageへ最大10件のAttachmentを紐付ける契約
- Voice Channelのjoin、leave、state更新、Provider-neutral Session契約
- `VOICE_STATE_UPDATE` Gateway Event
- Guild Member、Presence、Role、Permission、InviteのREST契約
- `MEMBER_JOIN`、`MEMBER_UPDATE`、`MEMBER_LEAVE`、`PRESENCE_UPDATE` Gateway Event
- Category、Direct Message、Thread、Message検索、Channel既読位置のREST契約
- `CHANNEL_CREATE`、`CHANNEL_UPDATE`、`CHANNEL_DELETE`、`READ_STATE_UPDATE` Gateway Event
- 人間が編集する分割 OpenAPI Schema
- REST API の Health Check と共通 Error Schema
- Gateway 接続 Lifecycle の JSON Schema
- Cursor Pagination の共通 Parameter と Page 情報
- Rate Limit の共通 Header、Error Body、Response
- Gateway Opcode と Intent の割り当て
- TypeScript 用 Gateway Runtime Constant の生成
- TypeScript と Go の型生成
- Schema 検証と生成差分を確認する CI
- Password による Account 登録、Login、Session 更新、Logout の OpenAPI Schema
- Bearer 認証と認証済み User 自身を取得する OpenAPI Schema
- Password と将来の Google OIDC が共有する Provider 非依存の Aster Session 契約
- Google OpenID Connect、PKCE S256、Desktop Deep Link、Aster Exchange Code の OpenAPI Schema
- Guild、Text/Voice Channel、Messageの取得・作成・更新・削除を行うOpenAPI Schema
- Message作成・更新・削除を配信するGateway Event Schema
- TypeScript用Gateway Event名Runtime Constant
- 同じText Channel内のMessageへ返信するOpenAPIとGatewayの参照契約
- Unicode絵文字によるMessage ReactionのOpenAPIとGateway Event契約
- Text Channelの入力開始を通知するOpenAPIとGateway Event契約
