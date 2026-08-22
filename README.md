# 🕶️ Projeto VR — Trapiche Santo Angelo

![Unity](https://img.shields.io/badge/Unity_6-000000?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![OpenXR](https://img.shields.io/badge/OpenXR-000000?style=for-the-badge&logo=khronosgroup&logoColor=white)

Experiência de realidade virtual que recria o complexo do **Trapiche Santo Angelo**, permitindo explorar o local em VR usando o XR Interaction Toolkit da Unity sobre OpenXR.

## 🧠 Sobre o projeto

O projeto reconstrói o ambiente em 3D (terreno, prédio principal, vegetação e elementos de cenário) e usa o Interaction Toolkit da Unity para locomoção e interação em realidade virtual — teleporte, manipulação de objetos e navegação por raycasting, típicos de experiências XR.

## 🧰 Tecnologias

- **Unity 6000.3.16f1** (Unity 6) com **URP** (Universal Render Pipeline)
- **XR Interaction Toolkit 3.3.1**
- **OpenXR Plugin 1.16.1** (compatível com Quest, headsets Windows Mixed Reality e outros dispositivos OpenXR)
- Modelagem/assets tratados em **Blender**

## ▶️ Como abrir o projeto

1. Instale o [Unity Hub](https://unity.com/download) e a versão **6000.3.16f1** do Editor (Unity 6).
2. Clone o repositório e adicione a pasta pelo Unity Hub ("Add project from disk").
3. Abra a cena principal em `Assets/CenaPrincipal.unity`.
4. Em `Edit > Project Settings > XR Plug-in Management`, confirme que o provedor **OpenXR** está habilitado.
5. Para testar sem headset, use o **XR Interaction Simulator** (incluso no XR Interaction Toolkit) para simular os controles.
