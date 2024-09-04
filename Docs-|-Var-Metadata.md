# 변수 메타데이터

변수는 사용자가 값을 변경할 수 있고 프롬프트 템플릿에 해당 값을 적용할 수 있는 기능이다.

## VarMetadata

```js
{
    "type": string,
    "name": string;
    "display_name": string; // optional
    "default_value": unknown // optional
}
```

| 필드 명 | 타입 | 설명 |
|--|--|--|
| type  | string | 변수의 타입. 아래 참조 |
| name | string | 변수명 |
| display_name | string | *optional* 사용자에게 보이는 변수명, 미지정 시 name과 동일 |
| default_value | any | 변수의 기본값 지정 |
| select_ref | string | 참조할 Selects 이름 |
| options | array [[SelectItem](/ai-front/wiki/Docs-%7C-Prompt-Metadata#SelectItem)] |  |
| element | [ArrayElementMetadata]() | 배열 원소 타입 지정 |

## 변수 타입

| 타입 | 설명 | 프로그램 내 값 | 기본값 |
|--|--|--|--|
| text | 텍스트 | (빈 문자열) |
| text-multiline | 텍스트 (여러줄) | (빈 문자열) |
| number | 숫자 | 0 |
| boolean | 참, 거짓 | false |
| select | 드롭다운 메뉴 | 첫번째 옵션 |
| struct | 구조체 | 하위 필드의 기본값 |
| array | 배열 | - |

## 타입 별 추가 필드

### select

```js
{
    "show_in_header": boolean; // optional
    "options": array; // optional
    "select_ref": string; // optional
}
```

| 필드명 | 타입 | 설명 |
|--|--|--|
| show_in_header | boolean | *optional* 상단 표시 여부, 기본값 false |
| options | array [[SelectItem](/ai-front/wiki/Docs-%7C-Prompt-Metadata#SelectItems)] | *optional* 드롭다운 옵션 목록 |
| select_ref | string | *optional* 참조할 [Selects](/ai-front/wiki/Docs-%7C-Prompt-Metadata#Selects) 의 *ref_name* |

*select_ref*는 [PromptMetadataRoot](/ai-front/wiki/Docs-%7C-Prompt-Metadata#promptmetadataroot) 또는 [PromptMetadata](/ai-front/wiki/Docs-%7C-Prompt-Metadata#PromptMetadata)의 *selects* 필드에 정의된 드롭다운 옵션을 가져온다.

*select_ref*와 *options*는 둘 다 없거나 둘 다 존재할 수 없으며 하나만 존재해야 한다. 

### struct

```js
{
    "fields": array;
}
```

| 필드명 | 타입 | 설명 |
|--|--|--|
| fields | array [[VarMetadata][VarMetadata]] | 구조체 내의 변수 목록 |

*fields* 배열에 들어가는 VarMetadata 원소는 *type*을 "struct"나 "array"로 지정할 수 없다.

### array

```js
{
    "element": ArrayElementMetadata;
}
```

| 필드명 | 타입 | 설명 |
|--|--|--|
| element | *ElementMetadata* | 배열 원소 타입 지정 |

*ElementMetadata* 타입은 [VarMetadata](#VarMetadata)와 유사하나 *name, display_name, show_in_header* 필드가 없다. 또, *type*을 "array"로 지정할 수 없다.

### text, text-multiline, number, boolean

추가 필드를 가지지 않는다.


[SelectItem]: /ai-front/wiki/Docs-%7C-Prompt-Metadata#SelectItem
[VarMetadata]: #VarMetadata
