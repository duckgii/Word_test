<div align="center">

# Word Test

**해커스 토익 기출보카 30일치 단어를 터미널에서 시험 보는 C++ 프로그램**

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Make](https://img.shields.io/badge/Makefile-6D00CC?style=flat-square&logo=gnu&logoColor=white)
![Platform](https://img.shields.io/badge/macOS_·_Linux-555555?style=flat-square&logo=linux&logoColor=white)

</div>

## 소개

토익 단어를 외우면서 직접 쓰려고 만든 프로그램입니다. 해커스 토익 기출보카의 1일차부터 30일차까지, 하루 약 40개 단어를 `words.txt`에 넣어 두고 날짜를 골라 시험을 봅니다. 단어 목록은 [이 블로그의 엑셀 파일](https://m.blog.naver.com/iireh/222511526229)을 옮겨 만들었습니다.

## 기능

| 메뉴 | 동작 | 상태 |
|:--:|:--|:--|
| 1 | 선택한 날짜의 단어를 순서대로 시험. 뜻 중 하나만 맞으면 정답 처리하고, 끝나면 틀린 단어와 내가 쓴 답을 모아 보여 준 뒤 틀린 것만 다시 시험 | 완료 |
| 2 | 무작위 순서로 전체 단어 시험 | 구현 중 |
| 3 | 단어 하나씩 외우기 | 구현 중 |
| 4 | 프로그램 종료 | 완료 |

입력 중에 Ctrl+D(EOF)가 들어오면 `cin` 상태를 초기화해 다음 입력을 계속 받습니다.

## 단어 파일 형식

한 줄에 단어 하나를 `날짜:영단어:뜻1:뜻2:...` 형식으로 적습니다. 모두 1,227줄입니다.

```
1:resume:이력서
1:applicant:지원자:신청자
1:requirement:필요조건:요건
```

## 실행

```bash
make
./Tester
```

## 파일 구조

```
.
├── main.cpp     날짜와 시험 종류 선택
├── Voca.hpp
├── Voca.cpp     words.txt 파싱, 시험 진행, 오답 정리
├── words.txt    1 ~ 30일차 단어
└── Makefile
```
