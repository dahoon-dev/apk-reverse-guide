# APK 역컴파일 (Reverse Engineering) 가이드

> 작성일: 2025-12-15  
> X(트위터) 및 공식 도구 기반 요약

## 목차
1. [개요](#개요)
2. [주요 도구](#주요-도구)
3. [기본 사용법](#기본-사용법)
4. [AI 에이전트 스킬 (X에서 인기)](#ai-에이전트-스킬-x에서-인기)
5. [추천 워크플로우](#추천-워크플로우)
6. [주의사항](#주의사항)
7. [유용한 링크](#유용한-링크)

---

## 개요

APK 역컴파일은 Android 앱의 DEX 바이트코드를 사람이 읽을 수 있는 형태로 변환하는 과정입니다.  
주로 **보안 분석, 연구, 본인 앱 디버깅** 목적으로 사용됩니다.

- **jadx**: Java 비슷한 코드로 읽기 좋음
- **apktool**: 리소스/매니페스트 추출 + smali 분해 및 재빌드

X(트위터)에서는 최근 AI 에이전트용 스킬들이 활발히 공유되고 있습니다.

---

## 주요 도구

| 도구 | 역할 | 장점 | 단점 | 공식 저장소 |
|------|------|------|------|-------------|
| **jadx** | DEX → Java 코드 디컴파일 | 가독성 최고, GUI 지원, 검색 편리 | 100% 완벽하지 않음, 재빌드 불가 | [skylot/jadx](https://github.com/skylot/jadx) |
| **apktool** | 리소스 + Manifest 디코딩 + smali 분해 | 수정 후 재빌드 가능 | smali는 읽기 어려움 | [iBotPeaches/Apktool](https://github.com/iBotPeaches/Apktool) |
| **Frida** | 런타임 후킹 (동적 분석) | 실시간 동작 관찰/수정 | 정적 분석과 함께 사용 | [frida/frida](https://github.com/frida/frida) |
| **Ghidra** | Native (.so) 분석 | 강력한 디스어셈블러 | 학습 곡선 높음 | [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) |

### 도구 비교 (실사용 기준)
- **코드 읽기** → jadx (또는 jadx-gui)
- **리소스/매니페스트 수정, 재패키징** → apktool
- **난독화 심한 경우** → smali로 직접 확인 + 여러 디컴파일러 비교

---

## 기본 사용법

### jadx
```bash
# 전체 디컴파일
jadx -d output_folder app.apk

# GUI로 열기
jadx-gui app.apk

# 특정 클래스만
jadx --single-class com.example.MainActivity app.apk
```

### apktool
```bash
# 분해 (decode)
apktool d app.apk -o decoded_folder

# 재빌드
apktool b decoded_folder -o rebuilt.apk

# 서명 (apksigner 또는 uber-apk-signer 사용)
# zipalign도 필요
```

### 설치 예시
```bash
# macOS
brew install jadx apktool

# 또는 GitHub Releases에서 직접 다운로드
```

---

## AI 에이전트 스킬 (X에서 인기)

최근 X에서 많이 공유되는 방식입니다. Claude Code, Cursor, Codex 등에 설치해 AI가 자동으로 분석/패치합니다.

### 1. newliver666/apk-reverse
- APK 디컴파일, 광고 제거, DEX 패치, 재패키징, Frida 분석 지원
- 설치:
  ```bash
  npx skills add newliver666/apk-reverse
  # 또는
  npx skills add https://github.com/newliver666/apk-reverse --skill apk-reverse
  ```
- GitHub: https://github.com/newliver666/apk-reverse

### 2. reverse-skill / REA 계열
- 여러 도구(JADX, apktool, Frida, IDA 등)를 AI가 상황에 맞게 선택
- APK, 바이너리, 펌웨어 등 다양한 대상 지원
- 예: `npx skills add ...` 형태로 설치

**주의**: 반드시 **본인 소유 또는 허가받은 대상**에만 사용하세요.

---

## 추천 워크플로우

1. **APK 구조 확인**  
   `unzip -l app.apk` 또는 `file app.apk`

2. **jadx로 코드 파악**  
   주요 로직, API 엔드포인트, 하드코딩된 키 등 검색

3. **apktool로 상세 분석**  
   AndroidManifest.xml, 리소스, smali 확인

4. **필요 시 수정 & 재빌드**  
   smali 수정 → apktool b → 서명 → 설치 테스트

5. **동적 분석**  
   Frida로 런타임 후킹, mitmproxy로 트래픽 분석

6. **Native 코드**  
   Ghidra로 .so 파일 분석

---

## 주의사항

- **법적 책임**: 본인이 소유하거나 명시적으로 허가받은 앱만 분석하세요. 무단 수정/배포는 저작권 침해 및 법적 문제가 될 수 있습니다.
- **난독화**: ProGuard/R8이 적용되면 변수명/클래스명이 사라져 가독성이 떨어집니다.
- **완벽하지 않음**: 어떤 디컴파일러도 100% 원본 소스를 복원하지 못합니다.
- **보안**: 신뢰할 수 없는 APK를 분석할 때는 격리된 환경(VM, 에뮬레이터)을 사용하세요.
- **재빌드 시**: 반드시 서명과 zipalign을 해야 설치 가능합니다.

---

## 유용한 링크

- jadx: https://github.com/skylot/jadx
- apktool: https://github.com/iBotPeaches/Apktool
- apktool 공식 사이트: https://apktool.org
- Frida: https://frida.re
- OWASP MASTG (Mobile Security): https://mas.owasp.org
- X 검색 키워드: `apk-reverse`, `jadx apktool`, `APK reverse skill`

---

*이 문서는 교육 및 연구 목적으로 작성되었습니다. 책임감 있게 사용하세요.*
