# Moviebox    
![test coverage](https://github.com/soeunkk/moviebox/blob/main/.github/badges/jacoco.svg)

<br>

## 🖥️ 프로젝트 소개

<br>

## 🕰️ 개발 기간
2022.12.26 ~ 

<br>

## ⚙ 개발 환경
* Java 11
* IDE: IntelliJ
* Framework: Spring Boot(2.x)
* Database: MySQL
* Build Tool: Gradle

<br>

## 🔍 프로젝트 구조
![system_diagram](https://user-images.githubusercontent.com/76913606/209569815-e66b622f-a9e1-4fcc-b674-700af832af14.png)

<br>

## ERD


<br>

## 📌 주요 기능
고객 관련 API
- 소셜 로그인
- 예매 내역 조회
- 관람 내역 조회
- 영화 예매/결제/예매 취소
- 관람평 등록/수정/삭제
- 관람평 좋아요/좋아요 취소
- 영화 관람평 조회

관리자 관련 API
- 로그인
- 관리자 등록
- 영화 정보 등록
- 상영 정보 등록
- 극장 등록
- 상영관 등록

그외 API
- 박스오피스 조회
- 극장 하루 상영 시간표 조회
- 이름으로 극장 조회
- 거리순으로 극장 조회
- 상영관 여석 수 조회
- 영화 관람평 조회

<br>

## 🛠 사용 기술 스택
1. 개발
- Spring Boot, Spring Security, Spring Batch, JWT, ElasticSearch
2. 테스트
- JUnit5, Mockito, Jacoco
3. 데이터베이스
- MySQL, Redis, JPA
4. 배포
- Github Action, AWS EC2, AWS S3, AWS RDS, AWS ElasticCache, AWS CodeDeploy
5. 문서화
- SpringRestDocs

<br>

## 🎇 배운 내용
- JWT, OAuth2
- 권한에 따라 제한적인 API (Spring Security)
- 테스트 주도 개발 (TDD)
- Spring Rest Docs로 API 문서화
- AWS S3를 이용한 파일 관리
- CI/CD 환경 구축
    - Github Action, Jacoco를 통한 테스트 자동화
    - Github Action, AWS S3, AWS CodeDeploy를 통한 배포 자동화