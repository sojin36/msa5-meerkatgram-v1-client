# 🐾 Meerkatgram Client (v1)

학원 수업에서 만드는 미니 SNS 프로젝트 **Meerkatgram**의 프론트엔드입니다.  
Vue로 화면을 만들고 Spring Boot 백엔드 API와 연결해서, 게시글을 작성하고 조회하는 SNS 서비스를 구현하는 것을 목표로 합니다.

## 📌 Tech Stack

![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat&logo=vuedotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white)

## 🔗 Related Repository

* Backend (Spring Boot): [msa5-meerkatgram-v1-api](https://github.com/sojin36/msa5-meerkatgram-v1-api)

## 📚 Study Contents

### 1. Project Setup

* Vite로 Vue 프로젝트 생성
* `package.json`으로 의존성과 실행 스크립트 관리
* `vite.config.js`로 개발 서버와 빌드 설정

### 2. Component

* `.vue` 파일 하나에 `<template>`, `<script>`, `<style>`을 함께 작성
* 화면을 작은 컴포넌트로 나누어 재사용
* `props`로 부모에서 자식 컴포넌트로 데이터 전달

### 3. Routing

* Vue Router로 페이지 이동 구현
* 게시글 목록, 상세, 작성 화면 연결

### 4. API 연동

* 백엔드 REST API를 호출해 데이터 주고받기
* 받아온 게시글 데이터를 화면에 출력

## 📁 Project Structure

```
msa5-meerkatgram-v1-client/
├── .vscode/
├── public/           # 정적 파일
├── src/              # Vue 소스 코드
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

## ⚙️ Getting Started

```bash
# 패키지 설치
npm install

# 개발 서버 실행
npm run dev
```

## 🚀 Progress

- [x] 프로젝트 초기 세팅
- [ ] 화면 레이아웃 구성
- [ ] 게시글 API 연동

## 🎯 Goal

Vue의 컴포넌트 구조와 데이터 흐름을 이해하고, 백엔드 API와 연결해서 실제로 동작하는 SNS 화면을 직접 만드는 것을 목표로 합니다.  
프론트엔드와 백엔드를 나눠 개발하고 연결하면서, 웹 서비스가 데이터를 주고받는 전체 흐름을 익히고자 합니다.

## 📝 Notes

학원 수업에서 선생님이 준 기획서를 바탕으로 단계별로 화면을 만들어 가고 있습니다.  
백엔드에서 만든 API를 화면에 직접 연결해 보면서, 프론트엔드와 백엔드가 함께 동작하는 방식을 이해하는 데 집중하고 있습니다.
