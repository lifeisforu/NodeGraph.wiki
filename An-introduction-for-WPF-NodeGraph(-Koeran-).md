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

## FlowChartView 생성

FlowChartView 를 생성하는 것은 NodeGraph.dll 어셈블리를 프로젝트 참조에 포함시키는 것으로부터 시작됩니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/NodeGraph_Reference.png)

다음으로 이를 추가하고자 하는 Visual 요소의 XAML 에서 네임스페이스를 추가해 줍니다. 위에서 봐서 알겠지만, Model, View, ViewModel 이라는 네임스페이스를 가지고 있기 때문에 그 중에 View 를 추가해 주시면 됩니다. 저의 경우에는 "ngv" 라는 이름으로 추가했습니다. 그리고 나서 FlowChartView 를 추가합니다.

> <Window x:Class="NodeGraphSamples.MainWindow"
>         xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
>         xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
>         xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
>         xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
>         xmlns:local="clr-namespace:NodeGraphSamples"
> 	xmlns:ngv="clr-namespace:NodeGraph.View;assembly=NodeGraph"
>         mc:Ignorable="d"
>         Title="MainWindow" Height="450" Width="800">
>     <Grid>
> 		<ngv:FlowChartView DataContext="{Binding Path=FlowChartViewModel, RelativeSource={RelativeSource AncestorType={x:Type local:MainWindow}}}"/>
> 	</Grid>
> </Window>










