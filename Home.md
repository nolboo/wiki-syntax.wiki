# Makrdown Wiki Syntax test of GitHub wiki vs Gitlab vs Bitbucket

각 서비스의 wiki-syntax 저장소의 위키에 동시에 올려서 마크다운 문법의 동작 유무를 테스트하기 위해 만든 문서.

* 1. [[john-gruber-markdown]], 2. [[github-flavored-markdown.md]], 3. [john-gruber-markdown](john-gruber-markdown.md)
* [[github-flavored-markdown]]
* [[php-markdown-extra]]

- 깃허브에선 `[[.md]]` 확장자는 깨진 이미지 링크로 처리되고, `[[wiki.png]]` 그림은 [[wiki.jpg]]으로 된다.
- 비트버킷은 `[[.md]]`가 그냥 일반문자로 처리된다.
- 깃랩은 `[[.md]]`는 아예 제거되어 생략된다. 2, 3번이 헷갈린다. 둘 중 하나가 아예 나타나지 않는다.

## 블럭인용

>>>
이것은 블럭인용이며 일반적인 경우에는 라인의 처음에 `>`를 전부 달아야 한다.
>>>

    >>>
    이것은 블럭인용이며 일반적인 경우에는 라인의 처음에 `>`를 전부 달아야 한다.
    >>>

>
이것은 블럭인용이며 일반적인 경우에는 라인의 처음에 `>`를 전부 달아야 한다.
>

    >
    이것은 블럭인용이며 일반적인 경우에는 라인의 처음에 `>`를 전부 달아야 한다.
    >

Nested 인용은 표준과 동일하다.

>첫번째 인용줄
>>두번째 인용줄
>>>세번째 인용줄

    >첫번째 인용줄
    >>두번째 인용줄
    >>>세번째 인용줄
