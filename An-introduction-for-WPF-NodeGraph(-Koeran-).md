노드 그래프를 위한 WPF 컨트롤 라이브러리입니다.

이 라이브러리는 UE4 의 BlueprintEditor 에서 영감을 받아 만들어졌습니다.

아래 그림에서 보이는 것처럼 노드는 3 개의 부분으로 나뉩니다; 노드 자체, 플로우( flow ) 포트, 프라퍼티( property ) 포트입니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/NodeParts.png)

* 플로우 포트는 노드간의 실행 흐름을 지정하기 위해서 사용됩니다. 서로 다른 방향을 가리키는 포트끼리만 연결될 수 있습니다. 예를 들어, 입력 포트는 출력 포트와 연결됩니다.
* 프라퍼티 포트는 노드간의 데이터 전송을 지정하기 위해서 사용됩니다. 서로 다른 방향을 가리키는 포트끼리만 연결될 수 있습니다. 예를 들어, 입력 포트는 출력 포트와 연결됩니다.

## Class Diagram

NodeGraph 는 MVVM( Model-View-ViewModel ) 패턴을 지원합니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/NodeGraph_ClassDiagram.png)

모든 Model 클래스들은 각각의 애트리뷰트를 가지고 있습니다. 이에 대해서 나중에 자세하게 설명하겠지만, 모든 애트리뷰트는 ViewModel 을 재정의할 수 있게 되어 있습니다.

만약 특별한 ViewModel 이나 View 가 필요하지 않다면 새로운 클래스를 생성해서 애트리뷰트를 지정하는 것만으로 기본 외형 및 동작을 지정할 수 있습니다.

## Node Creation




