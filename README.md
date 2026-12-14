# KLinux

**데스크톱은 macOS처럼, 서버는 RHEL처럼.**
KLinux는 Debian 12(bookworm)를 바탕으로 한국어 환경, macOS 스타일 데스크톱, RHEL 스타일 서버 기능과 Zero Trust 보안 도구를 한데 묶은 리눅스 배포판입니다.

> ⚠️ **개발 중 미리보기(Preview)** 입니다. 시험용으로만 쓰세요. 실제 업무 서버나 중요한 데이터가 있는 PC에는 아직 권하지 않습니다.

- 소개 페이지: https://klinux.store
- 만드는 과정(강의): [1강 배포판 만들기](https://leeblog.store/post/329/) · [2강 로고](https://leeblog.store/post/330/) · [3강 데스크톱 디자인](https://leeblog.store/post/332/)

## 다운로드

[**Releases**](https://github.com/leeyonghe/klinux/releases) 페이지에서 최신 ISO 를 받으세요.

| 항목 | 내용 |
|---|---|
| 파일 | `KLinux-<빌드날짜>-amd64.iso` (약 1.5GB) |
| 지원 PC | 64비트 x86_64, UEFI 와 BIOS 모두 부팅 |
| 기반 | Debian 12 (bookworm), 커널 6.1 |
| 형태 | Live ISO (설치 없이 바로 실행) |

### 받은 파일 확인 (권장)

Release 에 함께 올린 `SHA256SUMS` 와 비교합니다.

```bash
# Linux / macOS
sha256sum -c SHA256SUMS
```

```powershell
# Windows PowerShell
Get-FileHash .\KLinux-*-amd64.iso -Algorithm SHA256
```

## 실행 방법

1. **USB 로 실행**: [balenaEtcher](https://etcher.balena.io/) 또는 `dd` 로 ISO 를 USB 에 쓰고, 그 USB 로 부팅합니다.
   ```bash
   sudo dd if=KLinux-*-amd64.iso of=/dev/sdX bs=4M status=progress conv=fsync   # sdX 는 USB 장치
   ```
2. **가상 머신으로 실행**: Hyper-V(2세대, 보안 부팅 끔), VirtualBox, KVM 에 ISO 를 연결해 부팅합니다. 메모리 4GB 이상을 권합니다.
3. 부트 메뉴에서 **KLinux Live (amd64)** 를 고르면 자동으로 데스크톱에 로그인합니다.
   - 사용자 `user` / 비밀번호 `live` (Live 기본값. 원격 접속 기능을 켜기 전에 `passwd` 로 꼭 바꾸세요)

> 디스크 설치 프로그램(XFS, 디스크 암호화 지원)은 다음 미리보기에 들어갑니다. 지금 버전은 Live 실행만 됩니다.

## 특징

| 분야 | 내용 |
|---|---|
| 한글 | fcitx5 한글 입력기, Noto CJK 폰트, 한국어 로캘, 서울 시간대 |
| 성능 | zram 압축 스왑, BBR, 장치별 I/O 스케줄러, earlyoom, 저지연 커널 옵션 |
| 데스크톱 | XFCE 기반 macOS 스타일: 전역 메뉴바, 떠 있는 독, 동그란 창 버튼, 둥근 모서리·흐림 효과 |
| 기본 보안 | firewalld 기본 차단, AppArmor, 커널 하드닝, auditd, fail2ban, 자동 보안 업데이트 |
| 패키지 | Debian `apt` 와 Debian 보안 업데이트를 그대로 사용 |

## 서버 기능 (`klinux-server`)

평소에는 꺼져 있고, 필요할 때 켭니다. `klinux-server help` 로 전체 명령을 볼 수 있습니다.

```bash
klinux-server status                 # 상태 보기
sudo klinux-server enable cockpit    # 웹 콘솔 켜기 → https://<주소>:9090
sudo klinux-server enable kvm        # 가상 머신
sudo klinux-server scan standard     # OpenSCAP 보안 규정 점검
sudo klinux-server insights          # 시스템 점검 보고서
sudo klinux-server crypto FUTURE     # 시스템 전체 암호화 정책
```

| RHEL | KLinux | |
|---|---|---|
| Cockpit, Podman/Buildah/Skopeo, KVM, firewalld | 같은 프로그램 | 같음 |
| OpenSCAP, fapolicyd, LUKS, Pacemaker/Corosync, eBPF | 같은 프로그램 | 같음 |
| Crypto Policies, kpatch, System Roles, Insights, Image Builder | `klinux-crypto-policy`, livepatch 명령, Ansible 역할, lynis+debsecan 보고서, mkosi | 대체 |
| SELinux | 정책 포함, 기본은 AppArmor (디스크 설치 후 전환) | 선택 |
| IdM / AD | freeipa-client, sssd, realmd 로 가입 | 클라이언트 |
| Stratis, VDO | Debian 12 에 없음 → LVM 씬 프로비저닝·스냅샷 | 미지원 |

## Zero Trust (`klinux-zerotrust`)

```bash
sudo klinux-zerotrust enable     # 켜기 (기본은 꺼짐)
sudo klinux-zerotrust status     # 항목별 점검
sudo klinux-zerotrust disable    # 되돌리기
```

켜면 SSH 공개키(또는 짧은 유효기간 인증서)+OTP 2단계 인증, 외부 기본 거부와 WireGuard 관리망, 암호화 정책 FUTURE, sudo 매번 재인증·기록, USBGuard·fapolicyd 허용 목록, 감사 규칙이 함께 적용됩니다.

## 알려진 한계 (미리보기)

- 디스크 설치 프로그램이 아직 없습니다 (Live 전용).
- 보안 부팅(Secure Boot)을 켠 채로는 부팅되지 않습니다. 가상 머신에서는 보안 부팅을 꺼 주세요.
- 메뉴 모서리가 아직 각져 있습니다.
- 서버·Zero Trust 기능은 `sudo klinux-selftest` 로 점검할 수 있으며, 전체 검증은 진행 중입니다.
- Apple 의 로고·아이콘·글꼴은 쓰지 않습니다. 모양만 비슷한 KLinux 고유 디자인입니다.

## 라이선스

KLinux 는 Debian 12 패키지로 구성되며, 포함된 각 소프트웨어는 해당 프로젝트의 라이선스를 따릅니다.
