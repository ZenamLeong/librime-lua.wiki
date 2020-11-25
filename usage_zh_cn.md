# 歡迎 簡介！

**Welcome to librime-lua**

在這一頁中，將會告訴你如何為librime實作一個lua script

## 輸出你編寫的Lua Function 給 Librime-lua

### 創建Rime.lua
---

請在此處創建 Rime.lua 文件 `PATH_TO_RIME_USER_DATA_DIR/rime.lua`

這會是librime訪問你的lua組件的唯一入口，所有在`rime.lua`中定義的function會暴露給librime.

---

### 給 rime.lua 導入你編寫的lua function!

***rime.lua*** *已實作的lua function都位於 `librime-lua-src/example` 供參考*

```lua
-- translators:
	-- date_translator Details at `lua/date.lua`
	-- Translate `date` to current date.
	date_translator = require("date")

	-- time_translator Details at `lua/time.lua`
	-- Translate `time` to current time.
	time_translator = require("time")

	-- number_translator Details at `lua/number.lua`
	-- translate '/' + Digits to Digits in Han Character
	number_translator = require("number")
-- Filters:

	-- charset_filter Details at `lua/charset.lua`
	-- charset_filter； filter for CJK Extended Candidate
	-- charset_comment_filter: Add Comment for Specified charset
	local charset = require("charset")
	charset_filter = charset.filter
	charset_comment_filter = charset.comment_filter

	-- Details at `lua/single_char.lua`
	-- single_char_filter: Bringing Candidte with Single Character to first place by sorting Candidate
	single_char_filter = require("single_char")

	-- reverse_lookup Details at `lua/reverse.lua`
	-- ADD PINYIN comment to terra_pinyin
	reverse_lookup_filter = require("reverse")
```

### 將Lua Function 綁定至Rime組件上

在 Rime schema 裏面寫上以下配置

```yaml
engine:
  translators:
    - lua_translator@date
    - lua_translator@time
  filters:
    - lua_filter@charset
    - lua_filter@single_char_filter

```

這樣Rime就能夠使用你所定制的Lua Function了！

# 欲知曉更多有關Librime-lua 組件的信息？

> 去看[API頁面](https://github.com/ZenamLeong/librime-lua/wiki/api)來了解更多吧！