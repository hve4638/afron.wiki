## 로드

Windows 기준으로 `문서/AIFront/prompts/list.json`에서 list.json을 가져오게 된다.

## PromptMetadataRoot

```js
{
    "prompts" : array,
    "selects" : Selects // optional
}
```

list.json

| 필드 명 | 타입 | 설명 |
|--|--|--|
| prompts  | array | 프롬프트 메타데이터 |
| selects | [Selects](#Selects) | *optional* "select" 변수의 참조 대상 |

**레거시**

| 필드 명 | 타입 | 설명 |
|--|--|--|
| ~~selectref~~ | [Selects](#Selects) | selects로 대체됨 |


prompts 배열에 들어갈 수 있는 원소는 다음과 같다
- [PromptMetadata](#PromptMetadata)
- [PromptMetadataList](#PromptMetadataList)
- [ImportPromptMetadata](#ImportPromptMetadata)

## PromptMetadata

```js
{
    "key" : string,
    "name" : string,
    "path" : string,
    "vars" : array, // optional
    "selects" : Selects // optional
}
```

| 필드 명 | 타입 | 설명 |
|--|--|--|
| key  | string | 각 PromptMetadata의 고유한 값 |
| name | string | 외부에 노출되는 프롬프트명 |
| path | string | 프롬프트 템플릿 파일 경로 |
| vars | array [[VarMetadata](/hve4638/ai-front/wiki/Docs-%7C-Var-Metadata#VarMetadata)] | *optional* 변수 목록 |
| selects | [Selects](#Selects) | *optional* "select" 변수 참조 대상 |

`path`의 경로 규칙은 다음과 같다
- 경로는 상대 경로만 지정 가능하며 상위 디렉토리의 파일은 접근할 수 없다
- `list.json`에 직접 작성된 경우에 기준 경로는 `list.json`이 존재하는 디렉토리에서 파일을 찾는다
- 모듈 내에 작성된 경우에는 해당 모듈의 디렉토리에서 파일을 찾는다

**레거시**

| 필드 명 | 타입 | 설명 |
|--|--|--|
| ~~value~~ | string | path로 대체됨 |

## PromptMetadataList

```js
{
    "key" : string,
    "name" : string,
    "list" : array,
}
```

| 필드 명 | 타입 | 설명 |
|--|--|--|
| key  | string | 각 PromptMetadata의 고유한 값 |
| name | string | 외부에 노출되는 프롬프트 리스트명 |
| list | array | 프롬프트 메타데이터 목록 |

key는 PromptMetadata와 PromptMetadataList 전체에서 고유해야 한다

prompts 배열에 들어갈 수 있는 원소는 다음과 같다
- [PromptMetadata](#PromptMetadata)
- [ImportPromptMetadata](#ImportPromptMetadata)

[PromptMetadataList](#PromptMetadataList)는 중첩될 수 없다

## ImportPromptMetadata

```js
{
    "import" : string
}
```

| 필드 명 | 타입 | 설명 |
|--|--|--|
| import | string | 모듈 이름 |

모듈의 형식은 다음과 같다
- 디렉토리 명이 모듈 이름과 동일함
- 디렉토리 내 index.json 파일이 있고, 해당 파일은 [PromptMetadata](#PromptMetadata)의 포맷을 따라야 한다
- 프롬프트 템플릿의 경로는 모듈 경로로 지정되어야 한다


## Selects

```js
{
    [ref_name] : array [SelectItem]
}
```

[PromptMetadataRoot](#PromptMetadataRoot) 및 [PromptMetadata](#PromptMetadata)의 *selects* 필드에서 사용된다.

**Selects**는 scope를 가진다. [PromptMetadataRoot](#PromptMetadataRoot)와 그 하위에 속한 [PromptMetadata](#PromptMetadata)에서 동일한 *ref_name* 필드가 정의되어 있다면, 상위에서 정의된 필드는 해당 scope를 벗어나기 전까지 덮어씌어진다. 

### SelectItem

```js
{
    "name" : string,
    "value" : string
}
```

| 필드명 | 타입 | 설명 |
|--|--|--|
| name | string | 사용자에게 보이는 변수명 |
| value | string | 지정되는 값 |
