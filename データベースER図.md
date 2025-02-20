![データベースER図](https://www.plantuml.com/plantuml/dsvg/vLTRRzH657xVNp7Qb-nIWW88gK8K4RLBYsZI2qbV05dEUf8TuVMinbv2H928tK92eD0BbvH0IHkQA0r9MWgeQL5_pCJUpR_eiK_CZBSkKSaBg2-xzipvldCvtrnynFLCuJNhTg6BHBSVHhFBxQNxScAblVWeNFcku9vXJiCKPfsSBn1YqM6pQNj7kUFrctLAYdqdoFlSgx5g4MPhfcED2kPvr273fkrI6AjpXrThWeEn9vgqSA40VZvW5hpMAAaoKRKfgPi2t8mKQl4uZiLclMSviqX3y26RrbqoohmQCPqHcrgaAlYeIuOfzRG8RUPGRwn12HTUZHSArF6ODqQAJPSAzvGZWvzayAVqdy9laPWkISQJl7Onwo1XZbVQsrCcJSTb8muuENJeu-E73yDVx-30HyQn_dS_hVHL-WTWwAJETUozqq3HtHtpqBh9x8Fah2cgDLEKzXquK0RyOF-nJmOhY9kBSS7Fqlz11bCoM9R-xwTZfCNSXcsE6GxKLH7ixO60JhRd5blpw-6DQubbmtJTKIuiesQwjGvVuE0hO9J1Qk9cgYI3wp88fFzC1W_BCTmsNS-m-GXp3ClqgCTYT-aJEHdDNcmzyMNmIFfhqf-NmUDO53D-uhagA1XQklt6yzbeyePcK-SM6sPPe-ZkRz6jDMLaKPjsy8HJLpPdvfN9dZtmWm78u7AImYeabXRwBP9Ksc3MkLBoL8u7iQC6Jc7HqzaBIWwkJMd3i9Wf60LPjExDjMOVWEVsqjL45lhyAyf3vzJb4STd_0lPqUFvmjgLBD2aMLWmqCFYdSshlsxUcWuNfi59OaKTAyS6UhcnVYcrYNFALnY62WfhBQp5fWwFcJnwpeFM-3FjYy5h9u2jMYOIs7f64QXw9NFg5QU7pnYP3XjRu9GaHok2LhcmNcW5Iwjf1UTtf1NarBMYWXnxgMGwnQQmheSrs1RRkl8q-c9w2ul9v6WfLL7SBoWXzq0WsDqPV_FMDz7z1wNzFU7afV3QdOtdryew6UpAG5Rf7-mhTPqOw1seTEtkgdm61O3_lahlXrtb5u9TN0ad4pzrQjenS9iCDd_yVcDz6c6OmHkWtMnlKQPgI2bPjL4tKqDezg8XYONMlzrgIjU-KgoHzPeNH3v6XT0PKJv6RsP9lUIjDgI2nQPh4nURcjxHMaDAVQrXzDcDyK2yBw8fdhofMPLRcjc-dkm9ZmZfFyO3ECOXpA9kLR26nxZJUMWZ9hvqBIr7TxxCt0VSiVeGjxNzMbq8OCM4rvzbhA7OLEJKv1tIaw8s7rnwJTS3TjPGLKxFS3MIaKkgerWi-ZQGY4LDlffKT49TAa2PgnIqHAMWrJP2GO0Iol-kwQf3yM-supZGsN2ytg5O6e8EKq6TAksuskCQny-NH0dvg5UKXSw-uviTHYEePGnH2s_YMClMtPLeSIPS-oLSlGVb32V_wB0VDS_GPiFu9wRzv5cuVaN3ODuZ76fTuqtXOeJxow2EjrCG9eN7U09YhY5edJaM94KTSyYEMpt4kKrD1u3nbroSq98CxgSTlWXfOLcYsQdMvtDlo7qH3wjyYUHV3Rj8alWov9jyLYs0n-GXaC7jGi94niUxk_dvZY-9WwIuTsDz7RPvNGfoOlMKqvw_7DrSWndzBYVzhwEh4t9YlbZGYP1z_7pcxediODl9aSEE5osTNJzNCVHjoF70UWdvnCB6yxzQtoxAYPlIXqocYmMrtBVpeM-z_ys7Lltn_7N_yZvaaaGrQtKwGXshMRV_1W00)

```plantuml
@startuml
' 日本語の設定
skinparam {
  defaultFontName "MS Gothic"
  handwritten false
  monochrome true
}

' Hide the circle marking
hide circle

' Avoid problems with angled crows feet
skinparam linetype ortho

entity "users\nユーザー" as users {
  *id: int(10) unsigned <<PK>> <<AUTO_INCREMENT>> [ユーザーID]
  --
  *email: varchar(255) <<UNIQUE>> [メールアドレス]
  *display_name: varchar(100) [表示名]
  *password_hash: varchar(255) [パスワード(ハッシュ)]
  last_login_datetime: datetime [最終ログイン日時]
  *created: datetime [作成日時]
  *modified: datetime [更新日時]
  deleted: datetime [削除日時]
  ..
  インデックス
  --
  + email_idx(email)
  + users_email_UNIQUE(email)
}

entity "sleep_diaries\n睡眠日誌" as sleep_diaries {
  *id: int(10) unsigned <<PK>> <<AUTO_INCREMENT>> [睡眠日誌ID]
  --
  *user_id: int(10) unsigned <<FK>> [ユーザーID]
  *start_date: date [記録開始日]
  *end_date: date [記録終了日]
  *diary_name: varchar(100) [日誌名称]
  note: text [備考]
  *created: datetime [作成日時]
  *modified: datetime [更新日時]
  deleted: datetime [削除日時]
  ..
  インデックス
  --
  + user_id_idx(user_id)
  + start_date_idx(start_date)
  + fk_sleep_diaries_user_id(user_id)
}

entity "sleep_records\n睡眠記録" as sleep_records {
  *id: int(10) unsigned <<PK>> <<AUTO_INCREMENT>> [睡眠記録ID]
  --
  *sleep_diary_id: int(10) unsigned <<FK>> [睡眠日誌ID]
  *sleep_state_id: int(10) unsigned <<FK>> [睡眠状態ID]
  *record_date: date [記録日]
  *time_slot: time [時間枠(30分単位)]
  *record_type: ENUM('STATE','EVENT','MEAL') [記録種別]
  meal_type_id: int(10) unsigned <<FK>> [食事種別ID]
  note: text [備考]
  *created: datetime [作成日時]
  *modified: datetime [更新日時]
  deleted: datetime [削除日時]
  ..
  インデックス
  --
  + sleep_diary_id_idx(sleep_diary_id)
  + sleep_state_id_idx(sleep_state_id)
  + time_slot_idx(record_date, time_slot)
  + fk_sleep_records_sleep_diary_id(sleep_diary_id)
  + fk_sleep_records_sleep_state_id(sleep_state_id)
  + fk_sleep_records_meal_type_id(meal_type_id)
}

entity "sleep_states\n睡眠状態" as sleep_states {
  *id: int(10) unsigned <<PK>> <<AUTO_INCREMENT>> [睡眠状態ID]
  --
  *state_name: varchar(50) [状態名]
  *state_code: varchar(20) <<UNIQUE>> [状態コード]
  state_description: varchar(255) [状態の説明]
  *display_symbol: varchar(10) [表示記号]
  *display_order: int(10) unsigned = 0 [表示順]
  *created: datetime [作成日時]
  *modified: datetime [更新日時]
  deleted: datetime [削除日時]
  ..
  インデックス
  --
  + sleep_states_state_code_UNIQUE(state_code)
}

entity "meal_types\n食事種別" as meal_types {
  *id: int(10) unsigned <<PK>> <<AUTO_INCREMENT>> [食事種別ID]
  --
  *type_name: varchar(50) [種別名]
  *type_code: varchar(20) <<UNIQUE>> [種別コード]
  *display_symbol: varchar(10) [表示記号]
  *display_order: int(10) unsigned = 0 [表示順]
  *created: datetime [作成日時]
  *modified: datetime [更新日時]
  deleted: datetime [削除日時]
  ..
  インデックス
  --
  + meal_types_type_code_UNIQUE(type_code)
}

entity "users_sleep_preferences\nユーザー睡眠設定" as users_sleep_preferences {
  *id: int(10) unsigned <<PK>> <<AUTO_INCREMENT>> [睡眠設定ID]
  --
  *user_id: int(10) unsigned <<FK>> [ユーザーID]
  *preferred_bedtime: time [目標就寝時刻]
  *preferred_wakeup_time: time [目標起床時刻]
  *sleep_goal_hours: int(3) = 8 [目標睡眠時間]
  *is_reminder_enabled: boolean = true [リマインダー設定有無]
  *created: datetime [作成日時]
  *modified: datetime [更新日時]
  deleted: datetime [削除日時]
  ..
  インデックス
  --
  + user_id_idx(user_id)
  + fk_users_sleep_preferences_user_id(user_id)
}

' リレーションシップ
users ||--o{ sleep_diaries : "1人のユーザーは\n複数の睡眠日誌を持つ"
sleep_diaries ||--|{ sleep_records : "1つの睡眠日誌は\n複数の睡眠記録を持つ"
sleep_states ||--o{ sleep_records : "1つの睡眠状態は\n複数の睡眠記録で使用される"
meal_types ||--o{ sleep_records : "1つの食事種別は\n複数の睡眠記録で使用される"
users ||--o| users_sleep_preferences : "1人のユーザーは\n1つの睡眠設定を持つ"
@enduml
```