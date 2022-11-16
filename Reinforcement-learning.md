Reinforcement Learning

  * ベルマン方程式
  * マルコフ決定過程
  * モンテカルロ法
  * Temporal Difference
    * Q-learning
    * SARSA
  * DQN

  * [強化学習その2](https://www.slideshare.net/nishio/2-71708934)


#### スーパーマリオ

##### PyTorch

  * [Train a Mario-playing RL Agent — PyTorch Tutorials 1.7.1 documentation](https://pytorch.org/tutorials/intermediate/mario_rl_tutorial.html)
    * 日本語訳: [PyTorchチュートリアル（日本語翻訳版）](https://yutaroogawa.github.io/pytorch_tutorials_jp/)
  * 環境：OpenGym, [gym-super-mario-bros · PyPI](https://pypi.org/project/gym-super-mario-bros/)
    * `env.step` で返される `info`:
      * `{'coins': 0, 'flag_get': False, 'life': 2, 'score': 0, 'stage': 1, 'status': 'small', 'time': 400, 'world': 1, 'x_pos': 40, 'x_pos_screen': 40, 'y_pos': 79}`
  * 学習方法：Double DQN: [[1509.06461] Deep Reinforcement Learning with Double Q-learning](https://arxiv.org/abs/1509.06461)
  * ネットワーク構成：input -> (conv2d + relu) x 3 -> flatten -> (dense + relu) x 2 -> output
    * 元画像：256x224x3(RGB) => 画像をモノクロ化、縮小、4フレーム合成 => (84x84x1x4)
    * CNN: (4x84x84):kernel=8,stride=4 => (32x20x20):kernel=4,stride=2 => (64x9x9):kernel=3,stride=1 => (64x7x7)
    * FC: 3136(=64x7x7) => 512 => 512
  * 4フレーム単位に行動を選択、同じアクションで行動する
  * State: 4x84x84
  * Action: 2 (`env = JoypadSpace(env, [["right"], ["right", "A"]])`)
    * ０. 右に歩く
    * １. 右方向にジャンプ
  * 報酬：[env._get_reward](https://github.com/Kautenja/gym-super-mario-bros/blob/master/gym_super_mario_bros/smb_env.py#L395-L397)
    * 画面内X座標移動量＋時刻ペナルティ＋死亡ペナルティ

##### 他

  * [MarI/O - Machine Learning for Video Games - YouTube](https://www.youtube.com/watch?v=qv6UVOQ0F44&list=LL&index=3), [MarIQ -- Q-Learning Neural Network for Mario Kart -- 2M Sub Special - YouTube](https://www.youtube.com/watch?v=Tnu4O_xEmVk&list=LL&index=2)

.
