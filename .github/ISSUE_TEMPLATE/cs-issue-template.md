---
name: "CS Issue Template"
about: 주차별 CS 주제 선정 및 면접 질문 관리
title: "[N월 M주차] 주제"
---

## 📌 주차 / 주제

- **주차**: N월 M주차
- **CS 주제**: (예: Concurrency & Traffic Control)

<br>

## 🎯 이 주차의 목표

- 이번 주차에서 **반드시 설명할 수 있어야 하는 것**
- 면접에서 어떤 질문까지 대응하는 것을 목표로 하는지
- (예) 동시성 문제가 발생하는 원인을 설명할 수 있다
- (예) ConcurrentHashMap을 선택한 이유와 한계를 설명할 수 있다

<br>

## 📚 학습 범위

- (예) 프로세스 vs 스레드
- (예) Race Condition / Deadlock
- (예) synchronized vs ConcurrentHashMap
- (예) 프로젝트에서의 동시성 이슈

> 📌 **범위는 “키워드 단위”로 명확하게 작성**

<br>

## 🎤 면접 질문 세트

### Why 질문

- (예) 왜 synchronized 대신 ConcurrentHashMap을 사용했나요?
- (예) 이 문제가 단일 스레드 환경에서도 발생하나요?

### Trade-off 질문

- (예) ConcurrentHashMap의 단점은 무엇인가요?
- (예) 락을 더 줄일 수 있는 방법은 없었나요?

### Scale 질문

- (예) 트래픽이 10배 증가하면 현재 구조는 안전한가요?
- (예) 서버를 여러 대로 확장하면 어떤 문제가 생길 수 있나요?