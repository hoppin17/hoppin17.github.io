# Hoppin Lab

이것저것 다해보는 나의 연습장 — https://hoppin17.github.io

GitHub Pages(Jekyll)로 만든 개인 블로그입니다. 이 저장소에 올리면 1~2분 뒤 사이트에 반영됩니다.

## 폴더 구조

| 위치 | 하는 일 |
|---|---|
| `_posts/` | 글 파일. 이름은 `YYYY-MM-DD-영문-제목.md` |
| `_data/categories.yml` | 글 페이지의 카테고리 목록 |
| `assets/img/` | 글에 넣는 사진 |
| `assets/css/style.css` | 디자인 (왼쪽 사이드바) |
| `_layouts/`, `_includes/` | 화면 틀 |
| `index.html` | 글 페이지 (카테고리별 목록) |
| `projects/`, `about/` | 프로젝트, 소개 페이지 |
| `_config.yml` | 블로그 이름, 한 줄 소개, LinkedIn 주소 |

## 새 글 쓰기

`_posts/`에 파일을 만들고 맨 위에 아래처럼 적습니다.

```yaml
---
layout: post
category: infosec-practical
title: "글 제목"
description: "검색 결과에 보일 한두 문장 요약"
---
```

`category`에 들어갈 값:

| 값 | 카테고리 |
|---|---|
| `work` | 작업 기록 |
| `actuary-1-econ` | 공부·자격증 > 보험계리사 > 1차 > 경제학원론 |
| `infosec-written` | 공부·자격증 > 정보보안기사 > 필기 |
| `infosec-practical` | 공부·자격증 > 정보보안기사 > 실기 |
| `thoughts` | 생각·기록 |

새 카테고리가 필요하면 `_data/categories.yml`에 항목과 `id`를 추가하면 됩니다.

## 내 컴퓨터에서 미리보기

미리보기용 설정은 저장소 밖(`~/Git/Git_Blog/.preview`)에 있습니다.

```bash
cd ~/Git/Git_Blog/.preview && PATH=/opt/homebrew/opt/ruby/bin:$PATH BUNDLE_PATH=vendor bundle exec jekyll serve -s ../hoppin17.github.io -d ./_site --port 4000
```

브라우저에서 http://127.0.0.1:4000 을 엽니다.

## 검색 노출

- `sitemap.xml`은 jekyll-sitemap이 자동으로 만들고, `robots.txt`가 그 위치를 알려줍니다.
- Google Search Console 소유 확인 코드는 `_config.yml`의 `webmaster_verifications: google:`에 들어 있습니다.
