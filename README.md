<h1 align="center">Jaeseok Lee · 이재석</h1>
<p align="center">
  <b>AI / AX Engineering</b> — 현장 업무를 LLM 에이전트로 바꾸고, 평가하며 운영합니다.<br>
  M.S., Computer Engineering · Kookmin University
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/llama.cpp-444444?logo=cplusplus&logoColor=white" alt="llama.cpp">
  <img src="https://img.shields.io/badge/NVIDIA%20Jetson-76B900?logo=nvidia&logoColor=white" alt="NVIDIA Jetson">
  <img src="https://img.shields.io/badge/MCP-000000?logo=anthropic&logoColor=white" alt="Model Context Protocol">
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/ROS2-22314E?logo=ros&logoColor=white" alt="ROS2">
</p>

<a href="https://www.gitanimals.org/en-US?utm_medium=image&utm_source=Seooooooogi&utm_content=farm">
<img
  src="https://render.gitanimals.org/farms/Seooooooogi"
  width="600"
  height="300"
/>
</a>

---

### 🧭 What I Worked On — 2026

#### 🤖 LLM 업무 에이전트
- 일정·출결·운영 규정 질문에 **도구 호출(MCP)** 로 답하는 업무 도우미 구축·운영
- 문서 추출 → 개인정보 필터 → 임베딩·리랭킹으로 이어지는 **RAG 파이프라인** 구축
- 평가 결과를 근거로 업무 도우미를 RAG에서 **도구 호출 구조로 전환**

#### ⚡ 온디바이스 LLM 서빙
- **Jetson Orin Nano** 클러스터에서 llama.cpp 기반 서빙
- 양자화, speculative decoding, CUDA 커널 튜닝을 속도와 정확도 함께 측정하며 적용

#### 🏫 AX: 교육 운영 자동화
- 출결·서류·알림 반복 업무를 통합한 **운영 대시보드** (FastAPI + React)
- 새 **LMS** 개발 (Rust API, TypeScript 웹)
- **LLM 자동화**: 커밋 기반 일일 보고 요약, 과제 피드백 전달
- **Vision**: 화상 수업 화면의 얼굴 검출 + OCR 재실 확인

#### 🛠️ 에이전트 개발 환경
- 역할별 AI 에이전트를 함께 운영하는 **위임·검증 절차** 설계 (규칙, 훅, 리뷰 게이트)

#### 🦾 Physical AI · Robotics
- ROS 2 실습 환경 자동 구성, 협동로봇·그리퍼·비전 통합, Isaac Sim
- 비전 인식과 체스 엔진을 협동로봇에 연결한 시스템을 인계받아 정비

---

### 🔭 Interests

- 🛠️ **AI Agents & Dev Tooling** — LLM agents, Model Context Protocol (MCP), agentic / "vibe" coding
- 💬 **LLMs & Multimodal** — Vision-language models, LLM applications
- 🦾 **Robot Learning / VLA** — imitation learning, manipulation
- 🎨 **Generative Models** — diffusion models, image / video editing
- 🧊 **3D Vision** — 3D generative Models, NeRF / 3D Gaussian Splatting, texture & style transfer

### 🎓 Education
- **M.S. in Computer Engineering**, Kookmin University (2022.08 – 2025.02)
  — 3D reconstruction, avatar, generative models · Machine Intelligence Lab, advised by Prof. Jaekoo Lee
- **B.S. in Electronic & Information Engineering**, Seoul National University of
  Science and Technology (SeoulTech) (2015.03 – 2021.02)

### 📝 Selected Publications
- **[Controllable 3D Object Generation with Single Image Prompt](https://github.com/Seooooooogi/Control3D_IP)** — *ICPR 2024*
  — **Jaeseok Lee**, Jaekoo Lee
- **[Best Paper]** [텍스트–이미지 임베딩 간 적응적 스케일링을 통한 카테고리 간 텍스처 전이](https://github.com/Seooooooogi/Texture_project)
  — *5th Korea AI Conference 2024* — **Jaeseok Lee**, Yoonseok Kang, Jaekoo Lee

<details>
<summary>전체 논문 목록 보기 / Full publication list</summary>

- 어텐션 연산 제어를 통한 단일 이미지 입력 텍스처 전이의 3차원 일관성 향상 — *IPIU 2025* — **Jaeseok Lee**, Soye Kwon, Jaekoo Lee
- 의사 3차원 훈련 데이터를 통한 텍스처 생성 모델의 텍스처 품질 향상 — *KICS 2024* — Jaeseok Lee, Jaekoo Lee
- 사진–SMPL 추정을 통한 3차원 생성 아바타의 자세 변경 — *4th Korea AI Conference 2023* — Jaeseok Lee, Jaekoo Lee
- NeRF에서의 커리큘럼 학습 효과 비교 — *KICS 2023* — Jaeseok Lee, Junghyeon Seo, Jaekoo Lee
- 단일 사진을 이용하는 비디오 생성에서의 텍스트 기반 편집 — *KCC 2024* — Jaewoong Choi, Jaeseok Lee, Jaekoo Lee
- **[Best Paper]** 3D 가우시안 스플래팅을 활용한 3차원 객체 스타일 전이 — *IEIE 2024* — Soohyeon Seo, Yunseok Kang, Jaeseok Lee, Jaekoo Lee
- **[Best Paper]** 대규모 드론 맵핑을 위한 3D 가우시안 스플래팅의 효율성 향상 — *KCC 2024* — Yoonseok Kang, Jaeseok Lee, Jaekoo Lee

</details>

### 🏆 Highlights
- 🌐 **Exchange Scholar, University of California, Irvine** (2024.10 – 2025.02)
  — multimodal AI for healthcare (vision-language, embedded)
- 🥇 1st Award — Programmers AI Dev-Course (2022)
- 🥉 우수상 — vaiv × KCC Generative-AI Competition (2024)
- 📄 Multiple Best Paper awards (IEIE, Korea AI Conference)

<!-- Contact / Links — 보류 -->
<!-- (선택) GitHub stats 카드 — 사용자 확정 후 추가 -->
