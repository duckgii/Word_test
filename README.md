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

## 실행 가이드

처음 보는 분도 그대로 따라 할 수 있게 실제로 실행한 화면을 단계마다 붙였습니다. macOS(Apple clang 21)에서 찍었고, Linux에서도 명령은 같습니다.

### 준비물

| 항목 | 설치 방법 | 확인 명령 |
|:--|:--|:--|
| C++ 컴파일러, make | macOS: `xcode-select --install`<br/>Ubuntu: `sudo apt install build-essential` | `c++ --version` |
| Git | macOS는 위 명령에 포함<br/>Ubuntu: `sudo apt install git` | `git --version` |

### 1단계. 코드 받기

```bash
git clone https://github.com/duckgii/Word_test.git
cd Word_test && ls
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/Word_test/00-clone.png" width="720" alt="1단계: 저장소 받기">

### 2단계. 빌드하기

```bash
make
head -5 words.txt
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/Word_test/01-make.png" width="720" alt="2단계: make">

`Tester` 실행 파일이 생깁니다. `words.txt`는 프로그램이 시작할 때 읽는 단어 파일이라 `Tester`와 같은 폴더에서 실행해야 합니다.

### 3단계. 날짜와 메뉴 고르기

```bash
./Tester
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/Word_test/02-menu.png" width="900" alt="3단계: 날짜와 메뉴 선택">

화면에서 한 입력과 결과입니다.

| 입력 | 결과 |
|:--|:--|
| 날짜 `0` | 1~30 밖이라 다시 묻습니다 |
| 날짜 `1` | 1일차 단어로 시험 준비 |
| 메뉴 `5` | 없는 메뉴라 다시 묻습니다 |
| 메뉴 `2`, `3` | `아직 구현중입니다` |
| 메뉴 `4` | 프로그램 종료 |

### 4단계. 순서대로 시험 보기 (메뉴 1)

날짜 `1`, 메뉴 `1`을 고르면 1일차 단어가 순서대로 나옵니다. 뜻을 입력하고 Enter를 누릅니다. 뜻이 여러 개인 단어는 그중 하나만 맞혀도 정답입니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/Word_test/03-test-start.png" width="900" alt="4단계: 시험 시작">

이 화면에서는 1일차 단어 39개 중 3개(`requirement`, `candidate`, `professional`)를 일부러 `모름`으로 답하고 나머지는 맞혔습니다.

### 5단계. 오답 정리와 다시 보기

마지막 단어까지 답하면 틀린 개수와, 단어별로 정답과 내가 쓴 답을 나란히 보여 줍니다. `1`을 고르면 틀린 단어만 다시 시험합니다.

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/Word_test/03-test-end.png" width="900" alt="5단계: 오답 정리와 재시험">

다시 본 시험에서는 두 개를 맞히고 `professional`은 또 틀린 결과입니다. 시험이 끝나면 메뉴로 돌아오고, `4`로 종료합니다. 화면의 빈 줄은 보기 좋게 일부 줄였습니다.

### 6단계. 정리하기

```bash
make fclean
```

<img src="https://raw.githubusercontent.com/shinyeonggi/duckgii-readme-runner/main/assets/Word_test/04-clean.png" width="720" alt="6단계: make fclean">

### 자주 나는 문제

| 증상 | 원인과 해결 |
|:--|:--|
| macOS에서 `xcode-select: error: No developer tools were found` | 컴파일러가 설치되지 않은 상태입니다. `xcode-select --install`을 실행하고 설치가 끝난 뒤 다시 시도합니다. |

## 파일 구조

```
.
├── main.cpp     날짜와 시험 종류 선택
├── Voca.hpp
├── Voca.cpp     words.txt 파싱, 시험 진행, 오답 정리
├── words.txt    1 ~ 30일차 단어
└── Makefile
```
