- Colab의 각 코드 블록은 `[▶]` 버튼을 클릭하거나,  `ctrl + enter`로 실행할 수 있다. 모두 실행은 `ctrl + F9` 이다.
- Colab의 현재 파일 경로는 `/content`이다.
1. **Google Drive 연동**
    1. 파일 엑세스 허용: [Google Drive에 연결] 클릭
    2. 계정 선택: 사용할 [계정] 클릭
    3. 엑세스 동의: [허용] 클릭
    4. 좌측 [파일] 메뉴에서 [새로고침] 클릭하여 ‘gdrive’ 폴더가 생성된 것을 확인한다.
2. **Dependencies**
    1. 종속성을 설치한다.
    2. 추가로 [+코드]를 클릭하여 `!pip install wget`을 입력하고 실행한다.
3. **Model Download**
    1. 학습 모델이 포함된 session을 불러오는 경우, model download는 건너 뛴다.
    2. **Model_Version**
        1. 사용할 fine-tuning 버전을 선택한다.
    3. **Path_to_HuggingFace**
        
        
        | Model Version | Path to HuggingFace |
        | --- | --- |
        | 1.5 | runwayml/stable-diffusion-v1-5 |
        | V2.1-512px | stabilityai/stable-diffusion-2-1-base |
        | V2.1-768px | stabilityai/stable-diffusion-2-1 |
    4. 자동으로 모델이 이미 있는지 확인한 후, 구글 드라이브에 업로드한 token 값을 사용하여 모델을 다운로드 받아준다.
    5. /content`/stable-diffusion-custom` 폴더가 생긴 것을 확인한다.
4. **Dreambooth - Create/Load a Session**
    1. session을 생성하는 작업이다. 기존 session이 없으므로, 새 session을 만들기 위해 session name을 입력한다.
    2. **Session_Name**
        1. 피사체의 이름을 세상에 존재하지 않는 고유한 식별자로 입력한다.
        (예: tubalarvared (1).jpg, tubalarvared (2).jpg, tubalarvared (3).jpg …)
5. **Dreambooth - Instance Images**
    1. 코드를 실행하면 업로드 버튼이 나온다. [파일 선택]을 클릭하여 전체 이미지를 업로드한다. 이미지 명과 session 명이 같아야 한다. 또한 jpg와 png도 동일해야 한다.
    2. **Remove_existing_instance_images**
        1. Check: 기존 인스턴스 이미지를 삭제할 것이기 때문에 체크한다.
    3. **Smart_Crop_images**
        1. Uncheck: 이미지를 이미 잘라왔으므로, 체크 해제한다.
    
6. **Training - Start DreamBooth**
    1. **Resume_Training**
        1. Uncheck: 결과가 만족스럽지 않은 경우, 현재 모델을 계속 학습하기 위한 용도라 체크 해제한다.
    2. **UNet_Training_Steps**
        1. **학습 이미지 수 * 100** or **학습 이미지 수 * 150**
        2. 처음엔 1500개 이하로 시작해보고, 충분하지 않은 경우 200단계씩 늘리며 훈련을 재개하여 원하는 출력을 얻을 때 까지 테스트한다.
        3. Text Encoder만 훈련하는 경우, 값을 0으로 지정한다.
    3. **UNet_Learning_Rate**
        1. 2e-6: 이미지 분할 인코더의 학습률이다.
    4. **Text_Encoder_Training_Steps**
        1. 350: 작은 데이터 세트의 경우 200~450 step이면 충분하다. 과적합을 피하기 위해 작은 숫자를 유지하는 것이 좋으며, 비활성화 하려면 0으로 설정한다.
    5. **Text_Encoder_Learning_Rate**
        1. 1e-6: 텍스트 인코더의 학습률도 과적합을 피하기 위해 낮게 유지한다. 1e-6이 4e-7보다 높다.
    6. **Offset_Noise**
        1. Uncheck: 스타일을 학습하는 경우 사용하기 때문에 체크 해제한다.
    7. **External_Captions**
        1. Uncheck: 외부 캡션을 가지고 오는 용도로, 캡션을 사용하지 않을 것이기 때문에 체크 해제한다.
    8. **Resolution**
        1. 768: 해상도는 학습하는 이미지의 크기를 그대로 사용한다.
    9. **Save_Checkpoint_Every_n_Steps**
        1. Uncheck: 각 step별로 checkpoint 파일 저장 유무이다.
    10. **Save_Checkpoint_Every**
        1. 500: 몇 step으로 checkpoint 파일을 저장할 것인지 결정한다. 최소 200 step 단위가 적합하다. uncheck 했으므로 값은 무의미하다.
    11. **Start_saving_from_the_step**
        1. 500: 몇 step부터 checkpoint 파일을 저장할 것인지 결정한다.  uncheck 했으므로 값은 무의미하다.
    12. **Disconnect_after_training**
        1. Uncheck: 훈련이 끝났을 때 colab 연결 해제 여부이다. unit 낭비를 방지하기 위함이다. 
    
    학습이 완료되면 google drive 경로에 `.ckpt` 파일이 생성된 것을 확인할 수 있다. /content/gdrive/MyDrive/Fast-Dreambooth/Sessions/{session name}/{session name}.ckpt
    
7. **Training - Test The Trained Model**
    1. **Previous_Session**
        1. session name을 입력한다. 현재 진행 중인 학습 모델을 사용하는 경우 비워도 된다.
    2. **Use_Custom_Path**
        1. 만약 특정 모델을 선택하려면 원하는 모델의 hugging face 경로를 입력한다.
    3. **Ngrok_token**
        1. Ngrok 서버를 이용하는 경우 token을 입력한다.
    4. **Use_localtunnel**
        1. Gradio에 자격을 주기 위해 User와 Password를 입력할 수 있다. (선택사항)
    
    결과에 링크를 클릭하면 stable-diffusion webui 새 창이 뜨고, 만든 ckpt 모델로 테스트를 할 수 있다.