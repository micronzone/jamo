<div align="center">

# 자모자모

### 한글 파일명·텍스트 자모 분리 문제 해결 도구

[![Website](https://img.shields.io/badge/Web-jamo.micronzone.com-6366f1?style=flat-square)](https://jamo.micronzone.com/)

<br>

</div>

---

## 한 줄 소개

macOS(NFD)에서 만든 파일명이 Windows(NFC)에서 **ㅎㅏㄴㄱㅡㄹ**처럼 자모가 분리되어 보이는 문제를 브라우저에서 즉시 해결합니다.

## 주요 기능

| 기능 | 설명 |
|------|------|
| **파일명 변환** | 자모 분리된 파일명을 NFC 정규화하여 다운로드 |
| **텍스트 변환** | 분리된 자모 텍스트를 입력하면 즉시 결합 |
| **다중 파일** | 여러 파일을 한 번에 드래그 & 드롭으로 처리 |
| **일괄 다운로드** | 변환된 파일을 모두 한 번에 다운로드 |

## 특징

- **100% 브라우저 처리** — 파일이 서버로 전송되지 않습니다
- **설치 불필요** — 브라우저만 있으면 바로 사용
- **파일 / 텍스트 탭** — 파일명 변환과 텍스트 변환을 탭으로 전환
- **드래그 & 드롭** — 파일을 끌어다 놓기만 하면 자동 변환

## 어떻게 동작하나요?

1. macOS는 한글을 **NFD**(유니코드 정규화 방식 D)로 저장 — 자모를 분리하여 저장
2. Windows는 **NFC**(정규화 방식 C)를 사용 — NFD 파일명이 `ㅎㅏㄴㄱㅡㄹ`처럼 깨져 보임
3. 이 도구는 파일명과 텍스트를 **NFC로 변환**하여 어느 OS에서든 올바르게 표시

## 빠른 시작

1. [jamo.micronzone.com](https://jamo.micronzone.com/) 접속
2. 자모 분리된 파일을 드래그하거나 클릭하여 업로드
3. 자동 변환 후 **다운로드**

## 기술 스택

| 레이어 | 기술 |
|--------|------|
| **프론트엔드** | Vanilla JS, CSS (글래스모피즘 + 그라디언트 메시) |
| **폰트** | SUITE Variable |
| **정규화** | JavaScript `String.prototype.normalize('NFC')` |
| **인프라** | Docker, Nginx, Traefik |

---

<div align="center">

**[자모자모 바로 사용하기 →](https://jamo.micronzone.com/)**

</div>
