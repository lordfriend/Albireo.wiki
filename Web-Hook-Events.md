# Episode Event

When an episode is downloaded and ready to be played, this event will be emitted.

## data structure

The event object has the following structure:

| field name | type   | example                  | explanation                                         |
|------------|--------|--------------------------|-----------------------------------------------------|
| event_type | string | "EPISODE_DOWNLOAD"       | This value is constant value on this type of event. |
| episode    | object | `see the example below`  | the episode information.                            |

### episode object

```json
{
  "id": "f0317eb2-d487-4e89-9e8d-9cccffd73e00",
  "url": "https://yoursite.com/play/f0317eb2-d487-4e89-9e8d-9cccffd73e00",
  "bgm_eps_id": 711764,
  "name": "01",
  "name_cn": "没干劲的不正经老师",
  "status": 2,
  "episode_no": 1,
  "airdate": "2017-04-29",
  "thumbnail_image": {
    "url": "/pic/587b0a9b-c2ba-4f01-b553-6d14ed60f311/cover.jpg",
    "dominant_color": "#ffcfc3",
    "width": 600,
    "height": 400
  },
  "bangumi": {
    "id": "46a469ee-5041-4f7c-8bf3-43ea6166a728",
    "bgm_id": 174138,
    "name": "ロクでなし魔術講師と禁忌教典",
    "name_cn": "不正经的魔术讲师与禁忌教典",
    "summary": "厌恶魔术的魔术讲师所展开的叛逆英雄幻想剧！魔术与科学共同发展的世界——卢瓦佛斯。位于魔导大国·阿尔扎诺帝国南部的“阿尔扎诺帝国魔法学院”，是学习世界最先端魔术的最高学舍...",
    "image": "http://lain.bgm.tv/pic/cover/l/fb/9a/212500_858ip.jpg",
    "cover_image": {
      "url": "/pic/587b0a9b-c2ba-4f01-b553-6d14ed60f311/cover.jpg",
      "dominant_color": "#ffcfc3",
      "width": 600,
      "height": 400
    },
    "type": 2,
    "status": 1,
    "air_date": "2017-04-29",
    "air_weekday": 6,
    "eps": 12,
  }
}
```

# User Favorite Change Event

When user change its favorite, include add, change status of a favorite, this event will be emitted.

## data structure

| field name | type   | example                 | explanation                                              |
|------------|--------|-------------------------|----------------------------------------------------------|
| event_type | string | "USER_FAVORITE_CHANGED" | This value is constant value on this type of event       |
| favorites  | array  | see the example below   | A favorite object list with user_id replaced by token_id |

### favorite

```json
{
  "id": "808a7d09-629f-41a3-a1bc-0924a95c5cc6",
  "token_id": "afb23de8d",
  "bangumi_id": "46a469ee-5041-4f7c-8bf3-43ea6166a728",
  "status": 3
}
```