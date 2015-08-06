# Easyenc

## Plugin
基本的にプラグインを読み込んで実行

### Flow
1. pluginsフォルダ内のフォルダにあるplugin.jsonを読み込む
2. plugin.jsonにあるmainのjsを読み込む
3. plugin.jsonのparamsに沿って設定を行う

### Type
1. フレームサーバー(frameserver) only
2. 前処理(preprocess)
3. ソース(source) only
4. その他(others)
5. エンコーダー(video_encoder, audio_encoder, encoder)
6. マクサー(muxer) only
7. 後処理(postprocess)

### plugin.json
```json
{
    "name": "useful_plugin",
    "description": "All your friend use this.",
    "dependencies": [["avisynth", "vapoursynth"], "other_plugin"],
    "type": "preprocess",
    "main": "main.js",
    "params": {
        "path": {
            "description": "Path to settings json",
            "type": "file",
            "value": "${input.path}_useful.json"
        },
        "check": {
            "description": "All or nothing",
            "type": "boolean",
            "value": true
        },
        "signature": {
            "description": "Write your signature",
            "type": "string",
            "value": "Rndom Hack"
        },
        "list": {
            "description": "Select your answer",
            "type": "option",
            "value": {
                "value1": "yes",
                "value2": "no",
                "value3": "calcel"
            }
        }
        ...
    }
}
```

### main.js
```javascript
"use strict";

// Use promise
core.on("initialize", function(options) {
    return new Promise() {
        // Check plugins dependencies
    }
});

// Can use co module
core.on("postprocess", co.wrap(function *(options) {
    try {
        var some = yield new Promise(...);
    } catch(err) {
        options.error(err);
    }
    ...
});
```

#### options
```javascript
{
    path: {
        input: input,
        output: output,
        user: user,
        temp: temp
    },
    params: {
        path: "/path/to/input_useful.json",
        check: true
        ...
    },
    addons: {
        logo: {
            path: "ABC.logo"
        }
    },
    global: {
        info: {
            video: [],
            audio: []
        },
        ...
    }
}
```

### recipe.json
```json
{
    "path": {
        "input": "/path/to/input",
        "output": "/path/to/output",
        "user": "/path/to/user",
        "temp": "/path/to/temp"
    },
    "settings": {
        "resume": true
    },
    "plugins": [
        {
            "name": "useful_plugin",
            "params": {
                "path": "/path/to/input_useful.json",
                "check": true
                ...
            }
        }
    ],
    "addons": {
        "logo": {
            "path": "ABC.logo"
        }
    },
}
```
