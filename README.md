# Blog API with MongoDB

FastAPI와 MongoDB를 사용한 블로그 API 프로젝트입니다.

## 기술 스택
- **FastAPI**: Python 웹 프레임워크
- **MongoDB**: NoSQL 데이터베이스
- **Motor**: MongoDB 비동기 드라이버
- **Pydantic**: 데이터 검증

## 주요 기능
- 게시글 CRUD
- 댓글 기능 (중첩 Document)
- 태그 시스템
- 검색 및 필터링
- 페이지네이션
- 좋아요 기능

## 설치 및 실행

### 1. 가상환경 생성
```bash
python -m venv venv
source venv/bin/activate  # Mac/Linux
```

### 2. 패키지 설치
```bash
pip install -r requirements.txt
```

### 3. MongoDB 실행
```bash
# MongoDB 설치 후
mongod
```

### 4. 서버 실행
```bash
uvicorn main:app --reload
```

### 5. API 문서 확인
http://localhost:8000/docs

## 프로젝트 구조
```
blog-api/
├── main.py           # 메인 애플리케이션
├── database.py       # MongoDB 연결
├── models.py         # Pydantic 모델
├── requirements.txt  # 패키지 목록
└── ROADMAP.md       # 학습 로드맵
```

## 학습 목표
- MongoDB Document 기반 데이터 모델링
- NoSQL의 장단점 이해
- 비동기 프로그래밍 (async/await)
- RESTful API 설계
