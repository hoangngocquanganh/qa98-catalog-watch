# Báo cáo dò link bộ cài QA98

- Lượt chạy: 2026-11-30 10:31 UTC — catalog revision 378, 1014 khoá (gói × phiên bản) cần dò.
- Đã dò lượt này: **100** — đạt 87 (tải cả file kiểm SHA-256: 47), lỗi tạm 0, link chết 6, sai file 5, bỏ qua (file quá giới hạn tải thử) 2.
- Đang tạm ẩn: **10** (mới ẩn lượt này 1, vừa hiện lại 0).
- Đề xuất (proposals.json, dữ liệu chưa tin cậy): healthy 87, needs_review 11.

Ngưỡng: link chết / sai file ẩn sau 3 lượt lỗi, mỗi lượt cách lượt trước ≥ 6 giờ; lỗi tạm (timeout, 429, 5xx) không bao giờ ẩn; đang ẩn cần 2 lượt đạt (có kiểm SHA-256) mới hiện lại.

## Thùng rác — chờ duyệt

| Gói | Bản | Lý do | Từ lúc | Số lần lỗi | Ghi chú | Link đã thử |
|---|---|---|---|---|---|---|
| DelugeTeam.Deluge | 2.2.0 | url is not https | 2026-11-10 11:35 UTC | 51 | http://download.deluge-torrent.org/windows/deluge-2.2.0-win32-setup.exe | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/d/DelugeTeam/Deluge/2.2.0/DelugeTeam.Deluge.installer.yaml<br>http://download.deluge-torrent.org/windows/deluge-2.2.0-win32-setup.exe<br>http://download.deluge-torrent.org/windows/deluge-2.2.0-win64-setup.exe |
| Freeplane.Freeplane | 1.13.5 | sha256 mismatch | 2026-11-26 14:22 UTC | 10 | https://sourceforge.net/projects/freeplane/files/freeplane%20stable/Freeplane-Setup-1.13.5.exe/download expected 4261a47714ae3fcff1cf6ce33f4b186a10bc66baed605b60d167c598a0290816 got d4b65a2c9ad12dcfa7ec34e7a9cca6d1a08d6f2e5e023691d726365e24644959 | https://github.com/freeplane/freeplane/releases/download/release-1.13.5/Freeplane-Setup-1.13.5.exe<br>https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/f/Freeplane/Freeplane/1.13.5/Freeplane.Freeplane.installer.yaml<br>https://sourceforge.net/projects/freeplane/files/freeplane%20stable/Freeplane-Setup-1.13.5.exe/download |
| Microsoft.Office | 16.0.20228.20124 | sha256 mismatch | 2026-11-11 18:46 UTC | 48 | https://officecdn.microsoft.com/pr/wsus/setup.exe expected f266bc16834fbfae5aa7aca7c27ed5f393cac0bb2acebc2d5bb2dd7813cf7497 got daea2a1c2beef16e88dded58916b9c4d816ff247e76ee5ebb41c3810fee16be1 | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/m/Microsoft/Office/16.0.20228.20124/Microsoft.Office.installer.yaml<br>https://officecdn.microsoft.com/pr/wsus/setup.exe |
| PaulPacifico.ShutterEncoder | 20.5 | sha256 mismatch | 2026-11-23 02:54 UTC | 18 | https://www.shutterencoder.com/Shutter%20Encoder%2020.5%20Windows%2064bits.exe expected 18779ec1472e6ee4712ca7e74d1d03c19baee8add2315d675acc58673f9d8e0b got 888898bf804e80d6d6c320183cfb4d4ace727249ee641f5eb13b919326d12031 | https://www.shutterencoder.com/Shutter%20Encoder%2020.5%20Windows%2064bits.exe<br>https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/p/PaulPacifico/ShutterEncoder/20.5/PaulPacifico.ShutterEncoder.installer.yaml |
| PearAI.PearAI | 1.8.9 | HTTP 404 | 2026-11-17 08:34 UTC | 32 | https://pearai-app.nyc3.digitaloceanspaces.com/PearAI-latest/windows-x64/PearAISetup.exe | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/p/PearAI/PearAI/1.8.9/PearAI.PearAI.installer.yaml<br>https://pearai-app.nyc3.digitaloceanspaces.com/PearAI-latest/windows-x64/PearAISetup.exe |
| RazerInc.RazerInstaller.Synapse3 | 1.22.0.737 | HTTP 403 (repeated) | 2026-11-12 22:41 UTC | 45 | https://dl.razerzone.com/drivers/Synapse3/win/RazerSynapseInstaller_V1.22.0.737.exe | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/r/RazerInc/RazerInstaller/Synapse3/1.22.0.737/RazerInc.RazerInstaller.Synapse3.installer.yaml<br>https://dl.razerzone.com/drivers/Synapse3/win/RazerSynapseInstaller_V1.22.0.737.exe |
| TechPowerUp.GPU-Z | 2.72.0 | HTTP 404 | 2026-11-24 00:04 UTC | 16 | https://us1-dl.techpowerup.com/files/GPU-Z.2.72.0.exe | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/t/TechPowerUp/GPU-Z/2.72.0/TechPowerUp.GPU-Z.installer.yaml<br>https://us1-dl.techpowerup.com/files/GPU-Z.2.72.0.exe |
| TechPowerUp.NVCleanstall | 1.19.0 | redirect to non-https | 2026-11-13 18:16 UTC | 43 | https://closest-dl.techpowerup.com/files/NVCleanstall_1.19.0.exe | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/t/TechPowerUp/NVCleanstall/1.19.0/TechPowerUp.NVCleanstall.installer.yaml<br>https://closest-dl.techpowerup.com/files/NVCleanstall_1.19.0.exe |
| TechPowerUp.ThrottleStop | 9.7 | HTTP 404 | 2026-11-13 18:16 UTC | 43 | https://uk2-dl.techpowerup.com/files/ThrottleStop_9.7.zip | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/t/TechPowerUp/ThrottleStop/9.7/TechPowerUp.ThrottleStop.installer.yaml<br>https://uk2-dl.techpowerup.com/files/ThrottleStop_9.7.zip |
| VirtualDesktop.Streamer | 1.34.25 | sha256 mismatch | 2026-11-29 19:11 UTC | 3 | https://files.vrdesktop.net/files/VirtualDesktop.Streamer.Setup.exe expected 7d9396f3e1e95536bfb1c8c0aaef68e1e827679e6fab5ceb05ee1fbac5b14eee got 0bd9d30d39138be323f398dde360e7ff35420f97b491a5afff6cf439e26aef33 | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/v/VirtualDesktop/Streamer/1.34.25/VirtualDesktop.Streamer.installer.yaml<br>https://files.vrdesktop.net/files/VirtualDesktop.Streamer.Setup.exe |

Duyệt: sửa link / hash trong catalog rồi ký lại (bản mới => khoá mới, mục cũ tự hết tác dụng), hoặc chờ bot tự hiện lại khi link hết lỗi. Hiện lại bằng tay: xoá mục khỏi state.json (README).

## Vừa hiện lại

Không có.

## Đề xuất cần duyệt

| Gói | Bản | Loại | Bản đề xuất | URL đề xuất | SHA-256 đề xuất | Bằng chứng |
|---|---|---|---|---|---|---|
| DelugeTeam.Deluge | 2.2.0 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/d/DelugeTeam/Deluge/2.2.0/DelugeTeam.Deluge.installer.yaml winget manifest exists but installer does not serve the expected file |
| Freeplane.Freeplane | 1.13.5 | needs_review | — | https://sourceforge.net/projects/freeplane/files/freeplane%20stable/Freeplane-Setup-1.13.5.exe/download | 4261a47714ae3fcff1cf6ce33f4b186a10bc66baed605b60d167c598a0290816 | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/f/Freeplane/Freeplane/1.13.5/Freeplane.Freeplane.installer.yaml winget has same version with different sha256 |
| Microsoft.Office | 16.0.20228.20124 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/m/Microsoft/Office/16.0.20228.20124/Microsoft.Office.installer.yaml winget manifest exists but installer does not serve the expected file |
| PaulPacifico.ShutterEncoder | 20.5 | needs_review | — | https://www.shutterencoder.com/Shutter%20Encoder%2020.5%20Windows%2064bits.exe | 18779ec1472e6ee4712ca7e74d1d03c19baee8add2315d675acc58673f9d8e0b | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/p/PaulPacifico/ShutterEncoder/20.5/PaulPacifico.ShutterEncoder.installer.yaml winget has same version with different sha256 |
| PearAI.PearAI | 1.8.9 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/p/PearAI/PearAI/1.8.9/PearAI.PearAI.installer.yaml winget manifest exists but installer does not serve the expected file |
| RazerInc.RazerInstaller.Synapse3 | 1.22.0.737 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/r/RazerInc/RazerInstaller/Synapse3/1.22.0.737/RazerInc.RazerInstaller.Synapse3.installer.yaml winget manifest exists but installer does not serve the expected file |
| TechPowerUp.GPU-Z | 2.72.0 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/t/TechPowerUp/GPU-Z/2.72.0/TechPowerUp.GPU-Z.installer.yaml winget manifest exists but installer does not serve the expected file |
| TechPowerUp.NVCleanstall | 1.19.0 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/t/TechPowerUp/NVCleanstall/1.19.0/TechPowerUp.NVCleanstall.installer.yaml winget manifest exists but installer does not serve the expected file |
| TechPowerUp.ThrottleStop | 9.7 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/t/TechPowerUp/ThrottleStop/9.7/TechPowerUp.ThrottleStop.installer.yaml winget manifest exists but installer does not serve the expected file |
| VirtualDesktop.Streamer | 1.34.25 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/v/VirtualDesktop/Streamer/1.34.25/VirtualDesktop.Streamer.installer.yaml winget manifest exists but installer does not serve the expected file |
| AOMEI.Backupper.Standard | 8.5.1 | needs_review | — | — | — | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/a/AOMEI/Backupper/Standard/8.5.1/AOMEI.Backupper.Standard.installer.yaml winget manifest exists but installer does not serve the expected file |

same_artifact = cùng SHA-256 đã tải kiểm, chỉ đổi URL; new_artifact = bản mới hơn trong winget-pkgs (chưa tải, phải kiểm file + chữ ký trên máy quản trị trước khi ký catalog); retire_candidate = cả thư mục gói mất khỏi winget-pkgs.

## Đang lỗi, chưa đủ ngưỡng ẩn

| Gói | Bản | Lý do | Từ lúc | Số lần lỗi | Ghi chú | Link đã thử |
|---|---|---|---|---|---|---|
| AOMEI.Backupper.Standard | 8.5.1 | sha256 mismatch | 2026-11-30 10:31 UTC | 1 | https://www.aomeiget.com/download/adb/AOMEIBackupperStd.exe expected 660208acbd0d566823ae0628e9430d903a98d1f322dfdc90f54c2c62d8e49466 got 69d12457a6df03d7c7848bbd0ea1a7456b778b444f9501ce5899be619c71ca32 | https://raw.githubusercontent.com/microsoft/winget-pkgs/master/manifests/a/AOMEI/Backupper/Standard/8.5.1/AOMEI.Backupper.Standard.installer.yaml<br>https://www.aomeiget.com/download/adb/AOMEIBackupperStd.exe |
