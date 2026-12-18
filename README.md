# 사이퍼즈 내전 팀 짜기

빌드 과정이 없는 정적 사이트입니다. `index.html` 하나와 `profiles` 폴더로 되어 있습니다.

## 프로필 이미지 넣기

`profiles` 폴더에 아래 파일명으로 이미지를 넣으면 자동으로 표시됩니다. 정사각형 이미지를 추천하고, 없는 사람은 이름 첫 글자 아바타로 나옵니다.

| 이름 | 파일명 |
|---|---|
| 러너 | runner.png |
| 김뿡 | kimppung.png |
| 델로략국 | delloryak.png |
| 백곰파 | baekgom.png |
| 아구이뽀 | aguippo.png |
| 꽃핀 | kkotpin.png |
| 네클릿 | neklit.png |
| 금휘 | geumhwi.png |
| 연리 | yeonri.png |
| 견자희 | gyeonjahui.png |

jpg 등 다른 형식을 쓰려면 `index.html` 상단 `PLAYERS` 목록의 `img` 경로를 바꿔 주세요. 이름을 바꿀 때도 같은 곳을 고치면 됩니다.

## Vercel 배포

**방법 1: GitHub 연동 (추천)**
1. 이 폴더를 GitHub 저장소에 올립니다.
2. vercel.com → Add New → Project → 저장소 선택
3. Framework Preset은 **Other**, 나머지 설정은 그대로 두고 Deploy

이후 GitHub에 push할 때마다 자동으로 다시 배포됩니다.

**방법 2: CLI**
```bash
npm i -g vercel
cd cyphers-naejeon
vercel        # 미리보기 배포
vercel --prod # 실제 배포
```

## 기능
- 카드를 드래그해서 대기석 ↔ 팀 이동 (모바일 터치 지원, 팀당 최대 5명)
- 탱커 / 근딜 / 원딜 / 서폿 포지션 체크 (중복 가능), 팀별 포지션 인원 합계 표시
- 팀 이름 수정, 랜덤 배정, 팀 맞바꾸기, 결과 텍스트 복사
- 상태는 브라우저에 자동 저장 (새로고침해도 유지)
