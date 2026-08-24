Foi realizado os ajustes para a criação do composable da tela de login, adicionando os formatos e designer conforme necessário, e fazendo os ajustes que foram julgados necessários. Nesta etapa a principal dificuldade foi inicialmente o entendimento de como estava disposto a arquitetura do código preposto e em seguida como integrar os composables sem ter impedimento no modelView, alguns ajustes no gradel para rodar os previews.

1- adicionei essa linha "
android.overridePathCheck=true" no [gradle.properties](https://gradle.properties/). pq ele nao tava reconhecendo o endereço do meu arquivo ( uso o windows e tem acento no nome das pastas).

2- como alguns modelos preview do viewModel eu tive que adicionar essa condicional pra rodar o preview. "viewModel: PreferencesViewModel? = if (LocalInspectionMode.current) null else hiltViewModel()"

segue as imagens para de preview.

<img width="428" height="621" alt="tela_login" src="https://github.com/user-attachments/assets/b7bb6932-c659-46b9-8000-17697dfcb33c" />

<img width="358" height="497" alt="preference_screen" src="https://github.com/user-attachments/assets/c5f2f656-dec2-4852-9dca-23789ec15b0f" />

<img width="428" height="554" alt="list_screen" src="https://github.com/user-attachments/assets/401a3975-fbd5-42e7-a049-8fb3ddf150d9" />


Print dos composables rodando no device.

<img width="1214" height="711" alt="4918181847271934987" src="https://github.com/user-attachments/assets/88f29bf6-6267-4df1-a5ed-24bac0def06f" />

<img width="1240" height="686" alt="4918181847271934986" src="https://github.com/user-attachments/assets/0ed93535-f55e-4c24-90da-01bfe9214383" />

<img width="1254" height="703" alt="4918181847271934984" src="https://github.com/user-attachments/assets/0092adf3-c862-4d58-94c5-92b02938a7ca" />

<img width="1201" height="666" alt="4918181847271934985" src="https://github.com/user-attachments/assets/57f28f69-e5ee-41f7-b258-274eb5764370" />


