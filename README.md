# Vehicle-Sideslip-Angle-Estimation
기계학습실습 기말과제 - Vehicle Sideslip Angle Estimation

## 1. 프로젝트 소개
2026학년도 2학기 기계학습실습 기말 개별 프로젝트

일반 자동차에 장착된 센서 데이터를 이용하여 차량의 횡슬립각(Vehicle Sideslip Angle)을 예측하는 머신러닝 회귀 프로젝트이다.

횡슬립각은 차량이 바라보는 방향과 실제 이동 방향 사이의 각도로, 차량의 주행 안정성과 관련된 정보이다. 고가의 전문 측정 장비 없이 일반 차량 센서만으로 횡슬립각을 추정하는 것을 목표로 한다.

## 2. 데이터셋

- 데이터셋: Real-world Vehicle State Estimation Dataset (ReV-StED)
- 사용 파일: dataset.csv
- 원본 데이터 크기: 41,261행 × 65열
- 전처리 후 데이터 개수: 33,976개
- feature : 기존 차량 센서 9개
- Target: Correvit_vehiclesideslip_angle_COG

데이터 출처: https://zenodo.org/records/15270060<br>
공식 GitHub: https://github.com/MB-Team-THI/UAHL-RevStED

데이터 구성

- 학습 데이터: 23,783개 (70%)
- 검증 데이터: 5,096개 (15%)
- 테스트 데이터: 5,097개 (15%)
  
학습, 테스트 데이터 파일이 별도로 구성되어 있지 않고, dataset.csv 파일 1개를 사용한다.
연속적으로 측정된 주행 데이터의 특성을 고려하여 무작위로 섞지 않고 시간 순서대로 데이터를 분리하였다.
이를 통해 인접한 시점의 유사한 데이터가 학습 데이터와 테스트 데이터에 섞여 성능이 과대평가되는 것을 방지하였다.

Feature 설명 
- LatAcc_obd : 횡방향 가속도
- brake_pressure_obd : 브레이크 압력
- speedo_obd : 계기판 차량 속도
- SW_pos_obd : 스티어링 휠 조향각
- Yawrate_obd : 차체 회전 각속도(Yaw 각속도)
- VelFL_obd : 왼쪽 앞바퀴 속도
- VelFR_obd : 오른쪽 앞바퀴 속도
- VelRL_obd : 왼쪽 뒷바퀴 속도
- VelRR_obd : 오른쪽 뒷바퀴 속도
- Correvit_vehiclesideslip_angle_COG : Correvit 광학 센서로 측정한 차량 무게중심 기준 횡슬립각. (숫자형, 실수, °) 예측할 정답(Target)에 해당한다.
  
위 Feature는 모두 숫자형 실수 데이터이다.

특성 공학을 통해 생성한 Feature

- front_lr_diff : 오른쪽 앞바퀴 속도 - 왼쪽 앞바퀴 속도
- rear_lr_diff : 오른쪽 뒷바퀴 속도 - 왼쪽 뒷바퀴 속도
- front_rear_diff : 앞바퀴 평균 속도 - 뒷바퀴 평균 속도

## 3. 문제 해결 과정

1. 필요한 Feature 및 Target 선택
2. 결측치 확인 및 정차 데이터 제거
3. 시간 순서에 따라 학습, 검증, 테스트 데이터를 70:15:15 비율로 분리
4. 일부 회귀 모델에 StandardScaler 적용
5. 15개 회귀 모델의 성능 비교
6. 검증 RMSE가 가장 낮은 Extra Trees, CatBoost, XGBoost 선정
7. 하이퍼파라미터 조정을 통한 성능 개선
8. 모델별 예측값의 평균을 이용한 앙상블 모델 구성
9. 좌우 및 앞뒤 바퀴 속도 차이를 이용한 특성 공학
10. 최종 테스트 데이터 성능 평가

## 4. 평가 지표

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)

두 평가 지표의 단위는 횡슬립각과 동일한 도(°)이며, 값이 작을수록 예측 성능이 우수하다.

횡슬립각은 차량의 주행 안정성과 관련된 정보이므로 큰 예측 오차를 줄이는 것이 중요하다. 따라서 큰 오차에 상대적으로 민감한 RMSE를 주요 모델 선정 기준으로 사용하였다.

## 5. 실험 결과

하이퍼파라미터 조정 결과

- Extra Trees : 0.226971 → 0.216383
- CatBoost : 0.251255 → 0.233041
- XGBoost : 0.260391 → 0.246386

특성 공학 적용 결과

- 기존 센서 9개 : MAE 0.161431 / RMSE 0.211262
- 좌우 바퀴 속도 차이 추가 (11개) : MAE 0.160759 / RMSE 0.208087
- 앞뒤 평균 속도 차이 추가 (12개) : MAE 0.161225 / RMSE 0.210403
  
최종 테스트 결과

- 기존 센서 9개 : MAE 0.485382 / RMSE 0.877178
- 개선된 특성 11개 : MAE 0.478325 / RMSE 0.852724
  
최종적으로 Extra Trees, CatBoost, XGBoost의 평균 앙상블 모델과 11개의 입력 특성을 사용하였다.

## 6. 실행 환경

- Google Colab
- Python 3
- CPU 런타임

사용 라이브러리

- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- XGBoost
- LightGBM
- CatBoost


## 7. 실행 방법

7-1. 저장소 파일 구성
- main.ipynb : 데이터 전처리, 모델 학습, 성능 평가 코드
- dataset.csv : 프로젝트에 사용하는 차량 주행 데이터
- README.md : 프로젝트 설명 및 실행 방법

7-2. Google Colab 실행 방법
1. GitHub 저장소에서 main.ipynb 파일을 다운로드한다.
2. Google Colab에 접속하여 노트 업로드를 열어 main.ipynb 파일을 불러온다.
3. GitHub 저장소에서 dataset.csv 파일을 다운로드한다.
4. 런타임 연결 후 Google Colab의 파일 탭(좌측의 폴더 모양 아이콘을 클릭)을 통해 dataset.csv를 세션 저장소에 업로드한다.
5. 데이터셋이 /content/dataset.csv 경로에 존재하는지 확인한다.
6. 상단 메뉴에서 런타임 → 모두 실행을 선택한다.
7. 각 모델의 학습 결과, 하이퍼파라미터 조정 결과, 앙상블 및 특성 공학 적용 결과를 확인한다.

7-3. 데이터 파일 경로
코드에서는 다음 경로의 데이터 파일을 불러온다.

df = pd.read_csv('/content/dataset.csv')

별도의 데이터 폴더를 생성할 필요는 없으며, dataset.csv를 Colab의 /content 폴더에 업로드하면 된다.

Colab 런타임이 초기화되면 업로드한 데이터 파일이 삭제될 수 있으므로 이 경우 dataset.csv를 다시 업로드해야 한다.

## 8. 결론

회귀 모델 비교, 하이퍼파라미터 조정, 앙상블 및 특성 공학을 통해 횡슬립각 예측 성능을 개선하였다.

좌우 바퀴의 속도 차이를 추가했을 때 검증 RMSE는 0.211262에서 0.208087로 약 1.50% 감소하였으며,
테스트 RMSE는 0.877178에서 0.852724로 약 2.79% 감소하였다.

반면 앞뒤 바퀴의 평균 속도 차이까지 추가했을 때는 11개의 Feature를 사용한 경우보다 검증 성능이 감소하였다. 이를 통해 물리적으로 의미 있는 특성을 추가하더라도 반드시 예측 성능이 향상되는 것은 아님을 확인하였다.

또한 테스트 오차가 검증 오차보다 크게 나타났다. 
단일 주행 기록을 사용한 실험이라는 한계가 있으므로, 향후 다양한 차량 및 주행 조건의 데이터를 활용하여 일반화 성능을 추가로 검증할 필요가 있다.
