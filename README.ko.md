# KLinux

[English](README.md) | **한국어**

**가볍고 단정한 데스크톱, 든든한 서버 기능.**
KLinux는 Debian을 바탕으로 한국어 환경, 단정한 데스크톱, 기업용 서버 기능, Zero Trust 보안, 그리고 이 PC 안에서만 동작하는 AI 비서 **케이**와 코딩 비서 **에이**를 한데 묶은 리눅스 배포판입니다.

> ⚠️ **개발 중 미리보기(Preview)** 입니다. 시험용으로만 쓰세요. 실제 업무 서버나 중요한 데이터가 있는 PC에는 아직 권하지 않습니다.

- 소개 페이지: https://klinux.store
- 만드는 과정(강의 1~12강): [KLinux 배포판 만들기](https://leeblog.store/category/klinux-%EB%B0%B0%ED%8F%AC%ED%8C%90-%EB%A7%8C%EB%93%A4%EA%B8%B0/)
- KLinux 도구 업데이트 저장소(APT): [leeyonghe/klinux-apt](https://github.com/leeyonghe/klinux-apt)

## 버전

| 버전 | 기반 | 상태 | 내용 |
|---|---|---|---|
| **1.1 미리보기** | Debian 13 (trixie) | **데스크톱판·서버판, x86_64·ARM64 모두 지금 받을 수 있음** | 디스크 설치, 두 가지 화면 모양, FIPS 140-3 모듈, AI 비서 케이 등 ([아래](#11-미리보기에-들어가는-기능-준비-중)) |
| **1.0 미리보기** | Debian 12 (bookworm) | 지원 종료 (1.1 로 대체) | PC(amd64) 데스크톱 Live ISO |

## 다운로드

**1.1 미리보기 데스크톱판 x86_64 (권장):** [Releases → v1.1-preview](https://github.com/leeyonghe/klinux/releases/tag/v1.1-preview) — `KLinux-20261217-2225-desktop-amd64.iso` (약 2.0GB, 케이·에이 포함. AI 모델은 처음 쓸 때 받음)

**1.1 미리보기 서버판 x86_64:** 같은 페이지 — `KLinux-20261217-2240-server-amd64.iso` (약 1.8GB, 그래픽 데스크톱 없음, 글자 화면 설치 프로그램). 

**1.1 미리보기 서버판 ARM64 (UEFI):** 같은 페이지 — `KLinux-20261218-1123-server-arm64.iso` (약 1.9GB), 케이·에이 AI 엔진도 ARM 용으로 들어 있음.

**1.1 미리보기 데스크톱판 ARM64 (UEFI):** 같은 페이지 — `KLinux-20261218-1336-desktop-arm64.iso` (약 2.1GB, 케이·에이 포함). ARM64 판은 QEMU 에서 부팅을 시험했고, 실제 ARM 기기에서는 아직 시험하지 않았습니다.

모든 파일은 `SHA256SUMS` 로 확인.

**Docker 이미지 (서버 도구, x86_64·ARM64):** [lyhdra99/klinux](https://hub.docker.com/r/lyhdra99/klinux) — Debian 13 에 KLinux 명령, OpenSCAP, Ansible, lynis 를 담았습니다.

```bash
docker run --rm -it lyhdra99/klinux
```

이전 1.0 미리보기는 [v1.0-preview](https://github.com/leeyonghe/klinux/releases/tag/v1.0-preview) 에 남아 있으며, 아래는 1.0 안내입니다.

| 항목 | 내용 |
|---|---|
| 파일 | `KLinux-20261213-1436-amd64.iso` (약 1.5GB) |
| 지원 PC | 64비트 x86_64, UEFI 와 BIOS 모두 부팅 |
| 기반 | Debian 12 (bookworm), 커널 6.1 |
| 형태 | Live ISO (설치 없이 바로 실행) |

받은 파일은 함께 올린 `SHA256SUMS` 로 확인하세요.

```bash
sha256sum -c SHA256SUMS                                  # Linux / macOS
```
```powershell
Get-FileHash .\KLinux-*-amd64.iso -Algorithm SHA256      # Windows PowerShell
```

### 실행 방법

1. **USB 로 실행**: [balenaEtcher](https://etcher.balena.io/) 또는 `dd` 로 ISO 를 USB 에 쓰고 그 USB 로 부팅합니다.
   ```bash
   sudo dd if=KLinux-*-amd64.iso of=/dev/sdX bs=4M status=progress conv=fsync   # sdX 는 USB 장치
   ```
2. **가상 머신으로 실행**: Hyper-V(2세대, 보안 부팅 끔), VirtualBox, KVM 에 ISO 를 연결합니다. 메모리 4GB 이상을 권합니다.
3. 부트 메뉴에서 **KLinux Live (amd64)** 를 고르면 자동으로 데스크톱에 로그인합니다.
   - 사용자 `user` / 비밀번호 `live` (원격 접속 기능을 켜기 전에 `passwd` 로 꼭 바꾸세요)

### 1.0 미리보기에 들어 있는 것

| 분야 | 내용 |
|---|---|
| 한글 | fcitx5 한글 입력기, Noto CJK 폰트, 한국어 로캘, 서울 시간대 |
| 성능 | zram 압축 스왑, BBR, 장치별 I/O 스케줄러, earlyoom, 저지연 커널 옵션 |
| 데스크톱 | XFCE 기반: 전역 메뉴바, 독, 동그란 창 버튼, 둥근 모서리 |
| 기본 보안 | firewalld 기본 차단, AppArmor (웹 서버·AI 엔진 강제 정책, `klinux-server mac`), 커널 하드닝, auditd, fail2ban, 자동 보안 업데이트 |
| 서버 기능 | `klinux-server`: Cockpit, Podman, KVM, OpenSCAP, fapolicyd, Pacemaker, eBPF, 암호화 정책, Ansible 역할 4개 |
| Zero Trust | `klinux-zerotrust`: 공개키+OTP, 기본 거부 방화벽·WireGuard 관리망, USBGuard, 감사 규칙 |

1.0 의 한계: 디스크 설치 프로그램이 없고(Live 전용), 보안 부팅을 켠 채로는 부팅되지 않습니다.

## 1.1 미리보기에 들어가는 기능 (준비 중)

**1.1 의 모든 판을 지금 받을 수 있습니다: 데스크톱판(케이·에이 포함)·서버판, x86_64·ARM64.**

### 판과 아키텍처

| 판 | amd64 (PC, BIOS+UEFI) | arm64 (ARM 서버·노트북·가상 머신, UEFI) |
|---|---|---|
| **데스크톱판** | 단정한 데스크톱 + 케이 + 서버 기능 | 같음 (Windows 프로그램은 box64 번역으로 실험 지원) |
| **서버판** | X Window 없이 서버 기능만 (글자 화면에서도 한글 표시) | 같음 |

- **Debian 13** 기반 (커널 6.12, OpenSSL 3.5, XFCE 4.20)
- **디스크 설치 프로그램**: 데스크톱판은 그래픽 설치(Calamares), 서버판은 텍스트 설치. 기본 파일 시스템 Btrfs, 디스크 암호화(LUKS) 선택 가능
- **보안 부팅(Secure Boot)** 지원 (Microsoft 서명 shim + Debian 서명 GRUB)

### AI 비서 '케이'

- Qwen3-1.7B 를 llama.cpp 로 **이 PC 안에서만** 돌립니다. 대화 내용이 밖으로 나가지 않습니다.
- **Super+Space** 로 부르고, 터미널·SSH·서버판에서는 **`kei`** (또는 `케이`) 로 대화합니다.
- 한국어·영어·중국어·일본어로 **듣고(whisper.cpp) 말합니다(espeak-ng)**.
- KLinux 사용법은 내장 안내서에서 찾아 답하고, 앱 열기·검색·소리·타이머 같은 **허용된 동작만** 합니다. 끄기·다시 시작은 항상 확인합니다.
- 글쓰기 모드: `kei --spell`(맞춤법 고치기). `kei --lecture`(강의 문체)와 `kei --formal`(영어·중국어·일본어 격식체)은 베타입니다. 작은 글쓰기 전용 모델(Qwen2.5-1.5B)을 `klinux-ai setup write` 로 받아 씁니다.
- AI·음성 모델(약 1.5GB)은 처음 쓸 때 `klinux-ai setup` 으로 한 번 받습니다.

### 코딩 비서 '에이'

- Qwen2.5-Coder-Instruct(Apache-2.0)를 llama.cpp 로 **이 PC 안에서만** 돌립니다. 기본은 1.5B(약 1.1GB), 메모리 8GB 이상이면 7B(약 4.7GB)도 고를 수 있습니다.
- **Super+A** 로 창을 열고, 터미널·SSH·서버판에서는 **`ei`** (또는 `에이`) 로 묻습니다. `cat app.py | ei "설명해 줘"`, `ei -f app.py "버그 찾아 줘"`, `ei --cmd "어제 바뀐 파일 찾기"`.
- 에이는 코드와 명령을 **보여 주기만** 하고 스스로 실행하지 않습니다.
- 편집기 연결: `klinux-code editor` 가 VS Code·VSCodium 의 Continue 설정(OpenAI 호환 `/v1`, 자동 완성 `/infill`)을 보여 줍니다.
- 모델은 처음 한 번 `klinux-code setup` (7B 는 `klinux-code setup large`) 으로 받고, Qwen 공식 저장소 파일을 SHA256 으로 확인합니다.

### 데스크톱 편의 기능

| 기능 | 내용 | 명령 |
|---|---|---|
| 화면 모양 | 위쪽 메뉴바·독 모양(WhiteSur 테마)과 아래쪽 작업 표시줄·시작 메뉴 모양(Fluent 테마)을 명령 하나로 전환. 설치 뒤 처음 로그인하면 고르는 창이 뜸 | `klinux-look mac / windows` |
| 앱 스토어 | Debian 패키지 + Flathub 앱을 한 화면에서. Snap 앱도 한 번에 추가 | `klinux-store`, `sudo klinux-store snap` |
| 전원 관리 | 전원 연결: 성능 / 배터리: 절전 자동 전환 | `klinux-power` |
| 주변 기기·통신 | 블루투스, NFC 카드 리더(libnfc·pcscd), LTE/5G 모뎀(ModemManager), 직렬·CAN 장치, 네트워크 프린터·스캐너 기본 사용 가능 (서버판은 블루투스 꺼짐) | |
| 개인 파일 백업 | 외장 디스크·NAS 에 암호화·중복 제거 백업, 파일 하나만 복원 | `klinux-backup init / now / restore` |
| 펌웨어·디스크 | BIOS·SSD 펌웨어 업데이트, 디스크 고장 예고 알림 | `fwupdmgr`, `smartctl` |
| 원격 데스크톱 | Windows '원격 데스크톱 연결'로 접속 (기본 꺼짐) | `sudo klinux-server enable rdp` |
| 업데이트 | KLinux 도구를 .deb 패키지로 설치, 서명된 APT 저장소에서 업데이트 | `sudo apt update && sudo apt upgrade` |

### 보안

- **개인정보 보호**: 브라우저 격리(firejail), Wi-Fi 마다 다른 MAC 주소, DNS 암호화(`sudo klinux-server enable private-dns`)
- **FIPS 140-3 검증 모듈**: NIST CMVP 인증서 #5586 의 **OpenSSL FIPS Provider 3.5.9** 를 원본 소스에서 보안 정책대로 빌드해 넣었습니다. `sudo klinux-server fips enable` 로 켭니다.
  검증된 것은 이 암호화 모듈이며, **KLinux 배포판 전체가 FIPS 인증을 받은 것은 아닙니다.**
- 시스템 전체 암호화 정책에 `FIPS` 단계 추가, Zero Trust 와 FIPS 동시 사용

### 기업용 서버 기능

| 기능 | KLinux | 명령 |
|---|---|---|
| 웹 콘솔·컨테이너·가상화 | Cockpit, Podman/Buildah/Skopeo, KVM | `klinux-server enable cockpit / podman / kvm` |
| 보안 규정 점검 | OpenSCAP + 실패 항목 **해결 스크립트(bash·Ansible) 자동 생성** | `klinux-server scan standard` |
| 시스템 점검 보고서 | lynis + debsecan, **여러 서버 모아 점검**, 케이가 쉬운 말로 설명 | `klinux-server insights / fleet / explain` |
| 여러 서버 설정 자동화 | Ansible 역할 **14개** (사용자·SSH·암호화/FIPS·인증서·LVM·로그·감사·Podman·패치 …) | `klinux-server roles` |
| 시스템 스냅샷 | Btrfs + Snapper: 업데이트 전후 자동 스냅샷, **한 명령으로 되돌리기**, **부트 메뉴에서 스냅샷으로 부팅** | `klinux-snapshot last-update-undo` |
| 글자 화면 설정 도구 | 키보드로 쓰는 관리 화면 (서버판·SSH) | `sudo klinux-setup` |
| 여러 대 무인 설치 | 여러 대를 같은 설정으로 설치하는 파일 생성 | `klinux-server autoinstall` |
| 저장소 | **Stratis**(원본에서 빌드), **VDO**(중복 제거·압축), LVM 씬 프로비저닝 | `klinux-server enable stratis` |
| 고가용성 | Pacemaker/Corosync + OCFS2·DRBD·SBD | `klinux-server enable cluster` |
| 모니터링·다른 배포판 앱 | Prometheus node exporter (기본 꺼짐), distrobox | `klinux-server enable monitoring` |
| Windows 프로그램 실행 | .exe 더블클릭 → 처음 한 번 Wine 설치 후 실행 | `klinux-server enable windows` |

## 직접 빌드하기

ISO 를 만드는 설정과 스크립트(Debian live-build, Docker 로 빌드)는 별도 프로젝트로 관리합니다. 빌드 방법은 강의에서 단계별로 설명합니다.

## 라이선스

KLinux 가 직접 만든 부분(빌드 스크립트, 설정, `klinux-*` 명령, 케이 등)은 **GPL-3.0-or-later** 입니다. 전문은 [LICENSE](LICENSE), 저작권과 포함 소프트웨어 목록은 [NOTICE](NOTICE) 에 있습니다.

KLinux 는 Debian 패키지로 구성되며, 포함된 각 소프트웨어는 해당 프로젝트의 라이선스를 따릅니다.
원본에서 빌드해 넣은 구성 요소: OpenSSL FIPS Provider (Apache-2.0), llama.cpp·whisper.cpp (MIT), Qwen3 (Apache-2.0), Stratis (MPL-2.0 / Apache-2.0), grub-btrfs (GPL-3.0), WhiteSur 테마 (MIT / GPL-3.0), Fluent 테마 (GPL-3.0).
Apple, macOS, Microsoft, Windows 는 각 회사의 상표이며 KLinux 는 이들 회사와 관계가 없고, 이들의 로고·글꼴·배경화면을 넣지 않았습니다.
