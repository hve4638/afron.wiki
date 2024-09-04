## list.json

AI Front는 앱이 시작되면 `prompts/list.json`에서 프롬프트 목록을 가져옵니다.

list.json의 전체 구조를 타입스크립트 interface로 나타내면 아래와 같습니다.

```ts
// 최상위 구조
interface Root {
    prompts:Prompt[];
    selectref:VarRef;
}

interface Prompt {
    name : string;
    key : string;
    value? : string;
    list? : Prompt[];
    vars : { [key:string]:string|Var };
}

interface Var {
    name : string;
    display_name : string;
    type : string;
    default_value? : string;
    select_ref? : string;
    options? : { name:string, value:string }[];
}

interface VarRef {
    [key:string] : {
        name:string,
        value:string
    }
}
```

*interace 문법의 간단한 설명*
- `name : type` 은 `name` 이름의 필드에 `type` 구조의 값이 들어간다는 의미입니다.
    - ex. `var : VarRef`는 var 필드에 `VarRef` 구조가 작성되므로, 해당 필드를 작성하기 위해 `VarRef`의 구조를 확인해야 합니다.
- `name : type[]` 은 `name` 라는 필드에 `type` 구조가 배열로 작성되는 것을 의미합니다.
- `[key:string] : type` : 필드명이 문자열이며 필드의 값으로 `type` 구조가 오는 것을 의미합니다.
- 필드명 뒤에 `?`가 붙은 것은 필수가 아닌 필드를 의미합니다.

각 구조에 대한 설명은 아래를 참조하세요.

### 최상위 구조

`list.json` 의 구조는 다음을 따릅니다.

```ts
interface Root {
    prompts:Prompt[];
    selectref:VarRef;
}
```

- 최상위 객체에는 두 개의 필드 [prompts](#Prompts-구조), [selectref](#SelectRef-구조)가 존재합니다.

### Prompts 구조

```ts
interface Prompt {
    name : string;
    key : string;
    value? : string;
    list? : Prompt[];
    vars? : { [key:string]:string|Var };
}
```

- name : 사용자에게 노출되는 이름
- key : 프롬프트 고유 식별자
- value : 프롬프트의 파일명을 의미하며 *prompts/`value`* 경로에서 파일을 찾습니다. 하위 프롬프트가 존재한다면 생략합니다.
- list : 하위 프롬프트 목록을 생성합니다. 하위 프롬프트가 존재하지 않는다면 생략합니다.
    - 배열에 들어가는 요소는 하위 프롬프트의 정보를 나타내는 객체입니다.
    - list 내의 Prompt에는 list를 사용할 수 없습니다. 즉, 하위 프롬프트가 또 다른 하위 프롬프트를 가질 수 없습니다.
- vars : 사용하는 목록을 이용합니다. 구조는 [아래](#Var-구조)를 참조하세요

list와 value는 동시에 존재할 수 없습니다

### Var 구조

```ts
interface Var {
    name : string;
    type : string;
    display_name? : string;
    default_value? : string;
    options? : { name:string, value:string }[];
    selectref? : string;
}
```

프롬프트 템플릿의 변수로 사용됩니다. 사용자가 직접 편집할 수 있습니다.

- name : 변수명
- type : 변수의 타입을 지정합니다. 아래와 같은 타입을 넣을 수 있습니다.
    - `"select"` : 드롭다운 목록을 생성합니다. 사용자는 선택지 중 하나를 선택해 변수 값을 지정합니다. 
    - `"text"` : 사용자가 입력가능한 창을 보여줍니다.
    - `"text-multiline"` : 여러줄을 입력가능한 창을 보여줍니자.
- display_name (선택) : 사용자에게 노출되는 이름, 비워둘 시 name이 노출됩니다.
- default_value (선택) : 변수의 기본값을 지정합니다. 비워둘 시 select의 경우 드롭다운 첫번째 메뉴, 이외의 경우 공백이 기본값이 됩니다.
- options [type=select] : 드롭다운 아이템 리스트
    - name : 드롭다운 메뉴에서 사용자에게 노출되는 이름입니다.
    - value : 실제로 변수에 저장될 값입니다.
- selectref [type=select] : 참조할 VarRef의 키를 적습니다. options를 비워두지 않았다면 이 필드는 무시됩니다.

하위 호환성으로 `Var` 구조의 자리에 문자열를 적으면 다음과 같이 해석됩니다 : `{ name:"문자열", type:"select", selectref:"문자열" }`

### SelectRef 구조

```ts
interface SelectRef {
    [key:string] : {
        name:string,
        value:string
    }[]
}
```

select_ref를 통한 드롭다운 아이템 목록의 공유를 위해 사용됩니다.

- key : 필드명, select_ref로 이 목록을 가져올때 이 이름을 사용하여야 합니다.
- name : 드롭다운 메뉴에서 사용자에게 노출되는 이름입니다.
- value : 실제로 변수에 저장될 값입니다.

## 예시

```json
{
    "prompts" : [
        {
            "name" : "없음",
            "key" : "noprompt",
            "value" : "noprompt"
        },
        {
            "name" : "번역",
            "key" : "translate",
            "list" : [
                {
                    "name" : "범용",
                    "value" : "translate-normal",
                    "key" : "translate-normal",
                    "vars" : [
                        {
                            "name" : "lang",
                            "display_name" : "언어",
                            "type" : "select",
                            "selectref" : "lang"
                        },
                        {
                            "name" : "prefill",
                            "type" : "text",
                            "default_value" : "translate: "
                        }
                    ]
                },
                {
                    "name" : "소설",
                    "value" : "translate-novel",
                    "key" : "translate-novel",
                    "vars" : [ "lang" ]
                }
            ]
        }
    ],
    "selectref" : {
        "lang" : [
            { "name" : "한국어", "value" : "korean" },
            { "name" : "영어", "value" : "english" }
        ]
    }
}
```