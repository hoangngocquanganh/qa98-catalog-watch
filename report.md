# Báo cáo dò link bộ cài QA98

- Lượt chạy: 2026-12-05 00:08 UTC — catalog revision 411, 1016 khoá (gói × phiên bản) cần dò.
- Đã dò lượt này: **100** — đạt 86 (tải cả file kiểm SHA-256: 56), lỗi tạm 3, link chết 6, sai file 5, bỏ qua (file quá giới hạn tải thử) 0.
- Đang tạm ẩn: **13** (mới ẩn lượt này 3, vừa hiện lại 0).
- Đề xuất (proposals.json, dữ liệu chưa tin cậy): healthy 86, needs_review 11, transient 3.

Ngưỡng: link chết / sai file ẩn sau 3 lượt lỗi, mỗi lượt cách lượt trước ≥ 6 giờ; lỗi tạm (timeout, 429, 5xx) không bao giờ ẩn; đang ẩn cần 2 lượt đạt (có kiểm SHA-256) mới hiện lại.

## Thùng rác — chờ duyệt

| Gói | Bản | Lý do | Từ lúc | Số lần lỗi | Ghi chú | Link đã thử |
|---|---|---|---|---|---|---|
| AOMEI.Backupper.Standard | 8.5.1 | sha256 mismatch | 2026-11-30 10:31 UTC | 7 | https://www.aomeiget.com/download/adb/AOMEIBackupperStd.exe expected 660208acbd0d566823ae0628e9430d903a98d1f322dfdc90f54c2c62d8e49466 got 69d12457a6df03d7c7848bbd0ea1a7456b778b444f9501ce5899be619c71ca32 | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/a/AOMEI/Backupper/Standard/8.5.1/AOMEI.Backupper.Standard.installer.yaml<br>https://www.aomeiget.com/download/adb/AOMEIBackupperStd.exe |
| DelugeTeam.Deluge | 2.2.0 | url is not https | 2026-11-10 11:35 UTC | 57 | http://download.deluge-torrent.org/windows/deluge-2.2.0-win32-setup.exe | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/d/DelugeTeam/Deluge/2.2.0/DelugeTeam.Deluge.installer.yaml<br>http://download.deluge-torrent.org/windows/deluge-2.2.0-win32-setup.exe<br>http://download.deluge-torrent.org/windows/deluge-2.2.0-win64-setup.exe |
| Freeplane.Freeplane | 1.13.5 | sha256 mismatch | 2026-11-26 14:22 UTC | 15 | https://sourceforge.net/projects/freeplane/files/freeplane%20stable/Freeplane-Setup-1.13.5.exe/download expected 4261a47714ae3fcff1cf6ce33f4b186a10bc66baed605b60d167c598a0290816 got d4b65a2c9ad12dcfa7ec34e7a9cca6d1a08d6f2e5e023691d726365e24644959 | https://github.com/freeplane/freeplane/releases/download/release-1.13.5/Freeplane-Setup-1.13.5.exe<br>https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/f/Freeplane/Freeplane/1.13.5/Freeplane.Freeplane.installer.yaml |
| Glarysoft.GlaryUtilities | 6.50.0.54 | sha256 mismatch | 2026-12-02 11:16 UTC | 5 | https://download.glarysoft.com/gusetup.exe expected cd4be96c6b95fff0cc85b476e06129b1194418f2f3466c6e403f13d2be036fb1 got 34559d4d5beab9eea0293c4356e8c14df6a461e10ceb97b9b6c4d4d240bc2c97 | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/g/Glarysoft/GlaryUtilities/6.50.0.54/Glarysoft.GlaryUtilities.installer.yaml<br>https://download.glarysoft.com/gusetup.exe |
| KDE.Kate | 26.11.80 | HTTP 404 | 2026-12-04 08:23 UTC | 3 | https://cdn.kde.org/ci-builds/utilities/kate/release-26.12/windows/kate-release_26.12-13077-windows-cl-msvc2022-x86_64.exe | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/k/KDE/Kate/26.11.80/KDE.Kate.installer.yaml<br>https://cdn.kde.org/ci-builds/utilities/kate/release-26.12/windows/kate-release_26.12-13077-windows-cl-msvc2022-x86_64.exe |
| Logitech.OptionsPlus | 3.0.1033034 | sha256 mismatch | 2026-12-04 08:23 UTC | 3 | https://download01.logi.com/web/ftp/pub/techsupport/optionsplus/logioptionsplus_installer.exe expected ebdc8c4d9647a9d17652d2129563c4251d8c74adeee5d3dedca4551633437f7a got 76ceef2c2e1d6f5a7fac12f9b578065b59c766c12f6340acc32c1129f2685fc9 | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/l/Logitech/OptionsPlus/3.0.1033034/Logitech.OptionsPlus.installer.yaml<br>https://download01.logi.com/web/ftp/pub/techsupport/optionsplus/logioptionsplus_installer.exe |
| Mega.MEGASync | 6.7.1.0 | sha256 mismatch | 2026-12-04 08:23 UTC | 3 | https://mega.nz/MEGAsyncSetup32.exe expected d8c609a73b4ac6b8235ac668f351ed1dd39a7ba773ea10b5dd7a9c1f60780c43 got 01bdd2dacc6c68f6409163b53ce2b425f4da90c525c0f8eecb56e50133ec3f6e | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/m/Mega/MEGASync/6.7.1.0/Mega.MEGASync.installer.yaml<br>https://mega.nz/MEGAsyncSetup64.exe<br>https://mega.nz/MEGAsyncSetup32.exe |
| PaulPacifico.ShutterEncoder | 20.5 | sha256 mismatch | 2026-11-23 02:54 UTC | 24 | https://www.shutterencoder.com/Shutter%20Encoder%2020.5%20Windows%2064bits.exe expected 18779ec1472e6ee4712ca7e74d1d03c19baee8add2315d675acc58673f9d8e0b got 888898bf804e80d6d6c320183cfb4d4ace727249ee641f5eb13b919326d12031 | https://www.shutterencoder.com/Shutter%20Encoder%2020.5%20Windows%2064bits.exe<br>https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/p/PaulPacifico/ShutterEncoder/20.5/PaulPacifico.ShutterEncoder.installer.yaml |
| PearAI.PearAI | 1.8.9 | HTTP 404 | 2026-11-17 08:34 UTC | 39 | https://pearai-app.nyc3.digitaloceanspaces.com/PearAI-latest/windows-x64/PearAISetup.exe | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/p/PearAI/PearAI/1.8.9/PearAI.PearAI.installer.yaml<br>https://pearai-app.nyc3.digitaloceanspaces.com/PearAI-latest/windows-x64/PearAISetup.exe |
| RazerInc.RazerInstaller.Synapse3 | 1.22.0.737 | HTTP 403 (repeated) | 2026-11-12 22:41 UTC | 52 | https://dl.razerzone.com/drivers/Synapse3/win/RazerSynapseInstaller_V1.22.0.737.exe | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/r/RazerInc/RazerInstaller/Synapse3/1.22.0.737/RazerInc.RazerInstaller.Synapse3.installer.yaml<br>https://dl.razerzone.com/drivers/Synapse3/win/RazerSynapseInstaller_V1.22.0.737.exe |
| TechPowerUp.GPU-Z | 2.72.0 | HTTP 404 | 2026-11-24 00:04 UTC | 22 | https://us1-dl.techpowerup.com/files/GPU-Z.2.72.0.exe | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/t/TechPowerUp/GPU-Z/2.72.0/TechPowerUp.GPU-Z.installer.yaml<br>https://us1-dl.techpowerup.com/files/GPU-Z.2.72.0.exe |
| TechPowerUp.NVCleanstall | 1.19.0 | redirect to non-https | 2026-11-13 18:16 UTC | 49 | https://closest-dl.techpowerup.com/files/NVCleanstall_1.19.0.exe | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/t/TechPowerUp/NVCleanstall/1.19.0/TechPowerUp.NVCleanstall.installer.yaml<br>https://closest-dl.techpowerup.com/files/NVCleanstall_1.19.0.exe |
| TechPowerUp.ThrottleStop | 9.7 | HTTP 404 | 2026-11-13 18:16 UTC | 49 | https://uk2-dl.techpowerup.com/files/ThrottleStop_9.7.zip | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/t/TechPowerUp/ThrottleStop/9.7/TechPowerUp.ThrottleStop.installer.yaml |

Duyệt: sửa link / hash trong catalog rồi ký lại (bản mới => khoá mới, mục cũ tự hết tác dụng), hoặc chờ bot tự hiện lại khi link hết lỗi. Hiện lại bằng tay: xoá mục khỏi state.json (README).

## Vừa hiện lại

Không có.

## Đề xuất cần duyệt

| Gói | Bản | Loại | Bản đề xuất | URL đề xuất | SHA-256 đề xuất | Bằng chứng |
|---|---|---|---|---|---|---|
| AOMEI.Backupper.Standard | 8.5.1 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/a/AOMEI/Backupper/Standard/8.5.1/AOMEI.Backupper.Standard.installer.yaml winget manifest exists but installer does not serve the expected file |
| DelugeTeam.Deluge | 2.2.0 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/d/DelugeTeam/Deluge/2.2.0/DelugeTeam.Deluge.installer.yaml winget manifest exists but installer does not serve the expected file |
| Glarysoft.GlaryUtilities | 6.50.0.54 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/g/Glarysoft/GlaryUtilities/6.50.0.54/Glarysoft.GlaryUtilities.installer.yaml winget manifest exists but installer does not serve the expected file |
| KDE.Kate | 26.11.80 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/k/KDE/Kate/26.11.80/KDE.Kate.installer.yaml winget manifest exists but installer does not serve the expected file |
| Logitech.OptionsPlus | 3.0.1033034 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/l/Logitech/OptionsPlus/3.0.1033034/Logitech.OptionsPlus.installer.yaml winget manifest exists but installer does not serve the expected file |
| Mega.MEGASync | 6.7.1.0 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/m/Mega/MEGASync/6.7.1.0/Mega.MEGASync.installer.yaml winget manifest exists but installer does not serve the expected file |
| PaulPacifico.ShutterEncoder | 20.5 | needs_review | — | https://www.shutterencoder.com/Shutter%20Encoder%2020.5%20Windows%2064bits.exe | 18779ec1472e6ee4712ca7e74d1d03c19baee8add2315d675acc58673f9d8e0b | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/p/PaulPacifico/ShutterEncoder/20.5/PaulPacifico.ShutterEncoder.installer.yaml winget has same version with different sha256 |
| PearAI.PearAI | 1.8.9 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/p/PearAI/PearAI/1.8.9/PearAI.PearAI.installer.yaml winget manifest exists but installer does not serve the expected file |
| RazerInc.RazerInstaller.Synapse3 | 1.22.0.737 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/r/RazerInc/RazerInstaller/Synapse3/1.22.0.737/RazerInc.RazerInstaller.Synapse3.installer.yaml winget manifest exists but installer does not serve the expected file |
| TechPowerUp.GPU-Z | 2.72.0 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/t/TechPowerUp/GPU-Z/2.72.0/TechPowerUp.GPU-Z.installer.yaml winget manifest exists but installer does not serve the expected file |
| TechPowerUp.NVCleanstall | 1.19.0 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/t/TechPowerUp/NVCleanstall/1.19.0/TechPowerUp.NVCleanstall.installer.yaml winget manifest exists but installer does not serve the expected file |

same_artifact = cùng SHA-256 đã tải kiểm, chỉ đổi URL; new_artifact = bản mới hơn trong winget-pkgs (chưa tải, phải kiểm file + chữ ký trên máy quản trị trước khi ký catalog); retire_candidate = cả thư mục gói mất khỏi winget-pkgs.

## Đang lỗi, chưa đủ ngưỡng ẩn

| Gói | Bản | Lý do | Từ lúc | Số lần lỗi | Ghi chú | Link đã thử |
|---|---|---|---|---|---|---|
| Logitech.GHUB | 2026.7.992920 | sha256 mismatch | 2026-12-04 08:23 UTC | 2 | https://download01.logi.com/web/ftp/pub/techsupport/gaming/lghub_installer.exe expected 883399cfc1d45a38bc70d584dc4349fe031cf2402f8b17dc78812b3bb674e06c got 474e331fd69c62b04af1aaa931d2d22e82707de96400ee2dd8eae4be3ddd2695 | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/l/Logitech/GHUB/2026.7.992920/Logitech.GHUB.installer.yaml |
