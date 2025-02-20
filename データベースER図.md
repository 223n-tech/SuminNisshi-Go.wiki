![データベースER図](https://www.plantuml.com/plantuml/svg/rPRjJnH76C2_trynkI-23GPiI1fYZQR5bXZfI-KJDflXPewRi3TpcPqJ2PXmkwtAIrlx8af58mqMGX5ehPhIclunm-qT_qLdzc6xkzSjQSeN_NAtE_EyFx-TPyvv2ajLhxg54oYy-pXSsMflFjIDxVR6a-RszmLlWl4QbhYAfWi84Lh6TLTT45mDuof5nKkVeFU4gh1IqUnMC2UJaYb5EIfZrwDchIguA5MaCC9ArcdXUi7uUPyHyrgXgCHaoQMeYgLnCrwes7LOisBdhmf6K4sACPTMFJJ9L0LXFkvIWafIJ7geJAbAHUWoJjLKZI8XLKKK2fGhfgPGiUvHwLtXElXH1tze_xdvBIBieMWzokia8mE8STNLrzkDwjnZuzmuENFcmujdpvg_yoENFt26Xj_vUF3IuF1bipIQjZNqxgV6H4-FjKEhcBa3w2gMfGgMNQVx-xkD_iZmq4SZWw2tQlM2dxJ_WmxcTB2b_T-i-ad2l9gBfnoEgpGnqDTh0XfjhswqrlQQjx-896lOyoQ594u5UvMiB-lWQsDH1pkHcxak7NobWq3xBtJmkDkgkzXJZYl66NS8LbGnwov-GgFXocphcQ-39zhVrVwQ3fvQA9Rzo7D9KYD8qlBxBrV2MxTJCbL1M9bbXSBxluPBkuaGeIxjiDEScpzONaj4JfqoFn203cv6AUoOnE92lu6YIZkCNEkAdhhj8dJKWIqeUhnxFS71SocjEOHXoQZ1elLWjRNoo7XkRov6M6Js_nyUQPjfF6nyphyOkt0n7woJqGSQDGiAPdZOk7Um-Cl1qa9pVS4uYQGe9paoffVxUpTY6PjJFc4GgY6ijRvhHRcmbXIzfanh_ENsRF3A0N1OomY1msU08AbNj9UymdPvmibqs3bKZetai29fIKZoDojGsXGhi7yiLi1ccfKaoAcZaCc1BTOrcIlwNtHRyy_3pnSETI6P79Q0efX7E3YWTq2YQLpprkynZ1a1m104NXEyCkK7oh9BG5EcqY2MNGAnfAW09RndgSomv6ITvVdErqayPmF9uHgsBDOf2W3hPFjOL8F9DDKGJVO8whSd48Z6Cmx4IeAan4xtPcSfQ6Z_AOmwgmTgX7eboMgA2Tuv7a77Ncysjy9xNsOchv24ofmitqQzyGW-U7JZ5GKLUkKaTOldNxAI0G0c9UZM92rJINc9TjoIe8bm4uouoDKw7Y9W_TX34gAHb3XZb6IEdllRuSPoS_Vdviu3E80wv2Vn1AtNd7_gj9-zQExDftGWxt61NQSYwjA32D_iDeIy5Ij1KaRfOEdRI8bvZgHLnWcL3kLupBNj7XF2fPWRHNifjWbjwk1XtELPanQK9LoPQtss-fgCNZYHyX79dx8dK9JubcsclQ6kMu_s8T31tG9SpsTcUdh4TCUbR00L-_Rtzintd4P1DtQkyFRQpV3Ehjb9ZqNjVnCkDdHZhLZ86hBMPwOpOnoi6zbE6pdMOJ1sMeUlC0dzIEDm8XrXlB6-__BFrdSRkd57-oQJXMAwCZFvt-JHDSe40AIbSZX7EQbNtRy0)

```plantuml
@startuml Sleep Diary ER Diagram

' Hide the circle marking
hide circle

' Avoid problems with angled crows feet
skinparam linetype ortho

entity "users" as users {
  *id: int(10) unsigned <<PK>> <<AUTO_INCREMENT>>
  --
  *email: varchar(255) <<UNIQUE>>
  *display_name: varchar(100)
  *password_hash: varchar(255)
  last_login_datetime: datetime
  *created: datetime
  *modified: datetime
  deleted: datetime
  ..
  index: email_idx(email)
  ..
  コメント
  --
  ユーザー情報を管理するテーブル
}

entity "sleep_diaries" as sleep_diaries {
  *id: int(10) unsigned <<PK>> <<AUTO_INCREMENT>>
  --
  *user_id: int(10) unsigned <<FK>>
  *start_date: date
  *end_date: date
  *diary_name: varchar(100)
  note: text
  *created: datetime
  *modified: datetime
  deleted: datetime
  ..
  index: user_id_idx(user_id)
  index: start_date_idx(start_date)
  ..
  コメント
  --
  睡眠日誌の基本情報を管理するテーブル
}

entity "sleep_records" as sleep_records {
  *id: int(10) unsigned <<PK>> <<AUTO_INCREMENT>>
  --
  *sleep_diary_id: int(10) unsigned <<FK>>
  *sleep_state_id: int(10) unsigned <<FK>>
  *record_date: date
  *start_time: time
  *end_time: time
  note: text
  *created: datetime
  *modified: datetime
  deleted: datetime
  ..
  index: sleep_diary_id_idx(sleep_diary_id)
  index: sleep_state_id_idx(sleep_state_id)
  index: record_date_idx(record_date)
  ..
  コメント
  --
  睡眠記録の詳細を管理するテーブル
}

entity "sleep_states" as sleep_states {
  *id: int(10) unsigned <<PK>> <<AUTO_INCREMENT>>
  --
  *state_name: varchar(50)
  *state_code: varchar(20) <<UNIQUE>>
  state_description: varchar(255)
  *display_order: int(10) unsigned = 0
  *created: datetime
  *modified: datetime
  deleted: datetime
  ..
  コメント
  --
  睡眠状態の種類を管理するマスターテーブル
}

entity "users_sleep_preferences" as users_sleep_preferences {
  *id: int(10) unsigned <<PK>> <<AUTO_INCREMENT>>
  --
  *user_id: int(10) unsigned <<FK>>
  *preferred_bedtime: time
  *preferred_wakeup_time: time
  *sleep_goal_hours: int(3) = 8
  *is_reminder_enabled: boolean = true
  *created: datetime
  *modified: datetime
  deleted: datetime
  ..
  index: user_id_idx(user_id)
  ..
  コメント
  --
  ユーザーごとの睡眠設定を管理するテーブル
}

' リレーションシップ
users ||--o{ sleep_diaries : "1人のユーザーは\n複数の睡眠日誌を持つ"
sleep_diaries ||--|{ sleep_records : "1つの睡眠日誌は\n複数の睡眠記録を持つ"
sleep_states ||--o{ sleep_records : "1つの睡眠状態は\n複数の睡眠記録で使用される"
users ||--o| users_sleep_preferences : "1人のユーザーは\n1つの睡眠設定を持つ"

@enduml
```