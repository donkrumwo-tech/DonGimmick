@echo off
setlocal enabledelayedexpansion

REM ==========================================
REM  交互式 視頻(MP4/MOV 等) -> WebM 調參腳本
REM  支持：
REM    - 雙擊打開文件選擇窗口
REM    - 多選文件批量處理
REM    - 透明通道（Alpha）
REM ==========================================

REM 收集待處理文件列表到 file[1], file[2], ...
set "count=0"

REM 沒有拖拽參數：用文件選擇窗口（支持多選）
if "%~1"=="" (
    echo.
    echo 未檢測到拖拽文件，打開選擇窗口（可多選）...

    for /f "usebackq delims=" %%I in (`
        powershell -NoProfile -Command "Add-Type -AssemblyName System.Windows.Forms;$f = New-Object System.Windows.Forms.OpenFileDialog;$f.Filter = 'Video Files (*.mov;*.mp4;*.avi;*.mkv;*.webm)|*.mov;*.mp4;*.avi;*.mkv;*.webm|All Files (*.*)|*.*';$f.Multiselect = $true;if ($f.ShowDialog() -eq 'OK') {$f.FileNames | ForEach-Object {Write-Output $_}}"
    `) do (
        set /a count+=1
        set "file[!count!]=%%I"
    )

) else (
    REM 有拖拽參數：每個參數都當作一個文件
    for %%I in (%*) do (
        set /a count+=1
        set "file[!count!]=%%~fI"
    )
)

if %count%==0 (
    echo 未選擇文件，退出。
    pause
    exit /b
)

echo.
echo 已選擇 %count% 個文件：
for /L %%N in (1,1,%count%) do (
    echo   %%N. !file[%%N]!
)

:LOOP
echo.
echo ================= 調參輸入（本次對所有文件生效） =================
set "fps="
set "w="
set "crf="
set "keep_audio="

REM FPS
set /p fps=請輸入目標 FPS（例如 24；直接回車默認 24）： 
if "%fps%"=="" set "fps=24"

REM 寬度
echo.
set /p w=請輸入目標寬度像素（例如 720；輸入 0 表示不縮放，用原始尺寸；直接回車默認 720）： 
if "%w%"=="" set "w=720"

REM CRF 畫質
echo.
echo CRF 數值越低越清晰、體積越大；一般 28~36 比較合適。
set /p crf=請輸入 CRF（0-63，直接回車默認 32）： 
if "%crf%"=="" set "crf=32"

REM 音頻
echo.
set /p keep_audio=是否保留音頻？(Y=保留, 直接回車或其他=刪除音頻)： 

if /I "%keep_audio%"=="Y" (
    set "audio_opt=-c:a libopus -b:a 96k"
    set "audio_desc=保留音頻"
) else (
    set "audio_opt=-an"
    set "audio_desc=刪除音頻"
)

echo.
echo ---- 本次將對所有文件使用以下參數 ----
echo FPS        = %fps%
if "%w%"=="0" (
    echo 寬度      = 原尺寸
) else (
    echo 寬度      = %w% 像素（高度自適應）
)
echo CRF        = %crf%（越小越清晰、體積越大）
echo 音頻        = %audio_desc%

REM 組裝濾鏡與輸出後綴（所有文件共用）
if "%w%"=="0" (
    set "vf_webm=fps=%fps%"
    set "suffix=%fps%fps_full_crf%crf%"
) else (
    set "vf_webm=fps=%fps%,scale=%w%:-1:flags=lanczos"
    set "suffix=%fps%fps_%w%w_crf%crf%"
)

echo.
echo ===== 開始批量生成 WebM =====

REM 對每個文件逐一處理
for /L %%N in (1,1,%count%) do (
    set "input=!file[%%N]!"
    echo.
    echo --- 處理第 %%N 個文件 ---
    echo 源文件：!input!

    REM 解析文件名與目錄
    for %%F in ("!input!") do (
        set "name=%%~nF"
        set "dir=%%~dpF"
    )

    REM 原視頻體積
    for %%A in ("!input!") do set size_in=%%~zA
    set /a size_in_mb=size_in/1048576
    echo 原視頻體積：!size_in! bytes（約 !size_in_mb! MB）

    set "out_webm=!dir!!name!_!suffix!.webm"
    echo 輸出 WebM：!out_webm!

    echo ffmpeg -y -i "!input!" -vf "!vf_webm!" -c:v libvpx-vp9 -b:v 0 -crf %crf% -pix_fmt yuva420p -auto-alt-ref 0 -metadata alpha_mode="1" %audio_opt% "!out_webm!"
    ffmpeg -y -i "!input!" -vf "!vf_webm!" -c:v libvpx-vp9 -b:v 0 -crf %crf% -pix_fmt yuva420p -auto-alt-ref 0 -metadata alpha_mode="1" %audio_opt% "!out_webm!"
    echo ffmpeg 結束，錯誤碼：!errorlevel!

    if errorlevel 1 (
        echo ！該文件生成 WebM 失敗，請檢查 ffmpeg 輸出信息。
    ) else (
        for %%B in ("!out_webm!") do set size_out=%%~zB
        set /a size_out_mb=size_out/1048576
        echo WebM 體積：!size_out! bytes（約 !size_out_mb! MB）
    )
)

echo.
set "retry="
set /p retry=如果覺得體積/畫質不合適，輸入 Y 用新參數重新批量生成，直接回車退出： 
if /I "!retry!"=="Y" goto LOOP

echo.
echo 完成，已退出批量轉碼。
pause
endlocal
exit /b
