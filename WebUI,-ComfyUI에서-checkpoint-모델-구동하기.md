### checkpoint 파일 다운로드

먼저 google drive의 `Fast-Dreambooth/Sessions/{session name}/{session}.ckpt` 파일을 다운로드 한다.

다운로드가 완료되면 아래 경로에 ckpt 파일을 업로드한다.

- **ComfyUI**: \ComfyUI_windows_portable\ComfyUI\models\checkpoints
- **WebUI**: \stable-diffusion-webui\models\Stable-diffusion

### UI 실행

아래 실행 파일을 클릭하여 각 UI를 실행시킨다.

- **ComfyUI**: \ComfyUI_windows_portable\`run_nvidia_gpu.bat`
    - Nvidia 그래픽카드를 탑재한 컴퓨터를 사용하는 경우, `run_nvidia_gpu.bat`을 실행한다. Nvidia GPU를 최적화하여 더 빠르고 효율적으로 동작하게 한다.
    - Nvidia 그래픽카드가 없는 시스템에서는 `run_cpu.bat` 파일을 실행한다. 이 경우, CPU 기반으로 프로그램이 실행되기 때문에 GPU를 사용할 때보다 속도가 다소 느릴 수 있다.
- **WebUI**: \stable-diffusion-webui\`webui-user.bat`
    - 실행 전에 **webui-user.bat** 파일을 다음과 같이 수정해야 한다.
        
        ```python
        @echo off
        
        set PYTHON=
        set GIT=
        set VENV_DIR=
        **set COMMANDLINE_ARGS=--disable-safe-unpickle   # 해당 라인 수정**
        
        call webui.bat
        ```
        
        - 내가 생성한 ckpt 파일이 악성일 수 있기 때문에 프로그램이 이 파일을 읽지 않고 넘어간다. 하여 명령줄 인수를 사용해서 해당 검사를 건너뛸 수 있다.

### UI 설명

세부적인 기능들과 플러그인이 있지만, 기본적으로 사용하는 방법을 작성하였습니다.

- **ComfyUI**
    
    세부적인 기능들과 플러그인이 있지만, 기본적으로 사용하는 방법을 작성하였습니다.
    
    - 처음 실행하면 기본 로직이 구성되어 있다. 만약 새로 다시 기본 로직을 불러오고 싶다면 [Quick Menu]-[Load Default]를 클릭한다.
    - setting은 WebUI와 마찬가지로 동일하게 선택한다.
        - Sampling method: ddpm
    - [Queue Prompt]를 클릭하여 이미지를 생성한다.
    - 생성한 이미지는 아래 경로에서 확인할 수 있다.
        - \ComfyUI_windows_portable\ComfyUI\output
- **WebUI**
    - Stable Diffusion checkpoint: 사용할 checkpoint model을 선택한다.
    - txt2img tab
        - Prompt: 표현하고자 하는 명령어를 입력한다.
            
            (ex: 피사체의 class와 고유 session 입력)
            
        - Negative prompt: 부정 명령어를 입력한다.
            
            (ex: More than two nostrils)
            
        - Generation tab
            - Sampling method: DPM++ 2M Karras
                
                여러 sampling test 결과, 2D는 `DPM++ SDE Karras`, 3D는 `Euler` 라인들이 적합하다.
                
            - Sampling steps: 20
            - Width/Height: 768
                
                학습 이미지의 크기로 설정한다.
                
            - Batch count: 1
            - Batch size: 1
            - CFG Scale: 7
    - [Generate]를 클릭하여 이미지를 생성한다.
    - 생성한 이미지는 아래 경로에서 확인할 수 있다.
        - \stable-diffusion-webui\outputs\txt2img-images