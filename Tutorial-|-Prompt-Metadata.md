## list.json 작성

AIFront를 실행하면 Windows 기준으로 `문서/AIFront/prompts` 디렉토리에서 `list.json` 파일을 읽어옵니다.

```json
{
    "prompts" : []
}
```

list.json은 최상위 블록에 prompts 필드를 가집니다.

prompts는 **프롬프트 메타데이터**가 저장된 배열입니다. 배열의 원소로 [프롬프트 메타데이터 포맷](#프롬프트-메타데이터), [리스트 포맷](#프롬프트-메타데이터-리스트) 또는 [임포트 포맷](#모듈-임포트)이 들어갈 수 있습니다.


## 프롬프트 메타데이터

### 기본 포맷

```json
{
    "key" : "simple-translate",
    "name" : "Translate",
    "path" : "translator.md"
}
```

**프롬프트 메타데이터 포맷**은 list.json의 prompts 필드의 원소로 들어갑니다.

- key : 내부적으로 프롬프트를 구분하기 위한 고유한 값입니다.
- name : 사용자에게 표시되는 프롬프트의 이름입니다.
- path : 프롬프트 템플릿이 저장된 파일의 경로를 가르킵니다.
    - 기준 경로는 list.json이 위치한 `문서/AIFront/prompts`입니다.
    - 임포트된 메타데이터 포맷이라면, 베이스 경로는 해당 디렉토리의 경로가 됩니다
    - 상대 경로로만 작성할 수 있으며 상위 경로를 가리킬 수 없습니다.

### 변수

```json
{
    "key" : "simple-translate",
    "name" : "번역",
    "path" : "translator.md",
    "vars" : [
        {
            "name" : "language",
            "display_name" : "언어",
            "type" : "text",
            "default_value" : "english"
        }
    ]
}
```

**프롬프트 메타데이터 포맷**에 `vars` 필드를 추가해 변수를 추가할 수 있습니다.

변수는 불러오는 프롬프트 템플릿에서 사용할 수 있습니다.

- name : 변수명
- type : 변수의 타입
- display_name *\[optional\]* : 변수 편집 창에서 사용자에게 보여지는 변수의 이름으로, 지정하지 않을 경우 name이 그대로 사용됩니다
- default_value *\[optional\]* : 변수의 기본 값을 지정합니다.

## 프롬프트 메타데이터 리스트

```json
{
    "key" : "translate-list",
    "name" : "번역",
    "list" : []
}
```

- list : **프롬프트 메타데이터**가 담긴 배열입니다.

리스트 포맷을 사용하면 새로운 드롭다운 메뉴가 나타나게 됩니다.

## 모듈 임포트

```json
{
    "import" : "translate"
}
```

import 필드를 통해 **프롬프트 메타데이터**를 다른 모듈에서 가져옵니다.

모듈은 **프롬프트 메타데이터** 포맷을 가진 index.json가 존재하는 디렉토리를 뜻합니다. 모듈 내에서는 프롬프트 템플릿을 찾기 위한 기준 경로가 해당 모듈의 디렉토리가 됩니다.

```
문서\AIFront\prompts
├─ list.json
└─ translate
   ├─ index.json
   └─ translator.md
```

위는 디렉토리 구조의 예시입니다
- `list.json`에서 *translate* 모듈을 임포트 시, translate 디렉토리에서 프롬프트 메타데이터 포맷이 담긴 `index.json`를 찾습니다.
- `translate/index.json` 에서 *path : translator.md* 라면, translate 디렉토리 내에서 translator.md를 찾아 프롬프트 템플릿으로 가져오게 됩니다.

## 프롬프트 템플릿

프롬프트 템플릿은 CurlyBraceFormat 이라는 특수한 포맷을 사용합니다.

- `{{` 와 `}}`로 감싸진 텍스트는 특수하게 처리됩니다.

```


{{:input}}
```