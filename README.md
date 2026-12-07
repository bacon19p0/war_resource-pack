# war_resource-pack

국가전쟁 서버(NationWar 플러그인) 전용 리소스팩입니다.

## 다운로드

**[NationWar-ResourcePack.zip 받기](https://github.com/bacon19p0/war_resource-pack/raw/main/NationWar-ResourcePack.zip)**

- 플러그인 버전: 12.13.0
- SHA-1: `499a4c96e8b7103fe6f8eb2891d1eded335e7702`

## 넣는 법 (직접 쓰는 경우)

1. 위 링크로 zip 파일을 받습니다. **압축은 풀지 마세요.**
2. 마인크래프트 → 설정 → 리소스 팩 → "팩 폴더 열기"를 누르고 zip 파일을 그 폴더에 넣습니다.
3. 리소스 팩 화면에서 오른쪽(사용 중)으로 옮기고 완료를 누릅니다.

서버에 접속하면 리소스팩이 자동으로 적용되므로, 보통은 따로 넣지 않아도 됩니다.

## 서버에서 이 주소 쓰기

플러그인 `plugins/NationWar/config.yml`:

```yaml
resource-pack:
  url: "https://github.com/bacon19p0/war_resource-pack/raw/main/NationWar-ResourcePack.zip"
```

이렇게 하면 플러그인이 내장 웹 서버(포트 25566) 대신 이 주소로 리소스팩을 보냅니다. 포트를 따로 열 필요가 없습니다.
리소스팩이 바뀌면 이 zip도 새 버전으로 바꿔야 합니다 (서버의 `plugins/NationWar/resourcepack.zip` 과 같은 파일).

## 들어 있는 것

- 체력·마력·신성력·흑마력 숫자 HUD (바닐라 하트는 숨김)
- 경험치 카드, 수표, 마법 지팡이, 성경책, 흑마법서, 직업 장비·도구 모양
- 리소스팩이 없으면 이 아이템들은 종이·막대 같은 기본 아이템으로 보입니다.
