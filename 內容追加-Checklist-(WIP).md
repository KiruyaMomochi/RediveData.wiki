> ref: https://github.com/KiruyaMomochi/RediveData/commit/b3093b1c830309e665cae0fb2b89ff5ff6be9399#diff-c17a4efd811a6e931324317bde6efa0d77843f7184ca07f6609ef70a6c0002db

## 當新角色 {id} 追加時
- `actual_unit_background` 新增現實角色的背景
  - `unit_id` 為 {id}3{1,2}
- `album_production_list` 新增羈絆的記憶
  - 解放表演1
  - 羈絆Rank表演1 到 羈絆Rank表演7 或 羈絆Rank表演4
- `chara_identity` 新增角色的身份 id
  - 所以這啥？**TODO**
- `chara_story_status` 新增角色劇情狀態資料
  - 從第 2 話開始，到最終可用之章節
  - 同時需要更新同名角色的 `chara_id_*`
- `emblem_data` 新增角色稱號
  - `description_mission_id` 對應於 `emblem_mission_data` 中
  - 有三個稱號，分別為一星、三星與五星稱號
    一星稱號名稱為角色名稱，三星稱號名稱為 與{角色名稱}的羈絆
- `emblem_mission_data` 新增角色稱號所對應之任務
  - 有三個任務，分別為一星、三星與五星任務
    - 一星任務為 `讓{角色}成為夥伴`, 0, 0, 1
    - 三星任務為 `將{角色}升到★3`, 0, 0, 3
    - 五星任務為 `將{角色}升到★5`, 0, 0, 5
  - `mission_condition=6011`, `condition_value_1={id}01`, `system_id=501`
- `emblem_mission_reward_data` 中增加任務獎勵
  - 每個出現在 `emblem_mission_data` 中的新任務都應有對應獎勵
  - 一星、三星和五星任務均有 `15`(稱號) 類型獎勵一個
  - 五星任務另有 `8`, `91002` (寶石) 類型獎勵一個
- `skill_action` 增加角色技能行為
  - 需要注意技能描述，以前錯過
- `voice_group` 增加新角色和其他角色的互動語音
  - `voice_group_chara` 根據 `voice_group` 添加對應 `group_unit_id`

## 當新轉蛋 {id} 追加時
- 在 `banner` 新增轉蛋
- `gacha_data` 添加轉蛋資料
  - `10000-` 一般轉蛋 
  - `20000-` 白金轉蛋
  - `30000-` 獎勵轉蛋
    - 另需在 `prizegacha_data` 增加對應項
  - `70000-` ★3確定白金轉蛋
- `gacha_exchange_lineup` 增加角色交換資料

## 當新的「登入獎勵」追加時
- `login_bonus_data` 增加登入獎勵資料
- `login_bonus_detail` 增加每日獎勵的詳細資料

## 當新活動 {id} 追加時
- 在 `campaign_schedule` 新增活動

## {id} 六星才能開花時

- `album_production_list` 增加才能開花演出和新的羈絆 Rank 表演
- `chara_story_status` 增加角色劇情對其數值的提升
- `emblem_data` 追加六星稱號
- `emblem_data` 追加六星任務
- `emblem_mission_reward_data` 追加六星任務所對應的獎勵
- `enemy_parameter` 增加敵人資料
- `enemy_reward_data` 增加擊敗敵人獲得的獎勵

## 當活動復刻時

### 信賴度

- 更新或追加 `dear_chara` 中的活動 id
- 更新或追加 `dear_setting` 中的活動 id
- 更新或追加 `dear_story_data` 中的活動 id
- 更新或追加 `event_story_data` 中的活動 id

## 當等級上限解放時

- `clan_invite_group` 追加新等級的選項
- `experience_team` 增加新主角等級所對應的總經驗值、最大體力、體力超出上限、體力回復數
- `experience_unit` 增加新等級對應的總經驗值
