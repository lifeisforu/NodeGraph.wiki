노드 그래프를 위한 WPF 컨트롤 라이브러리입니다.

이 라이브러리는 UE4 의 BlueprintEditor 에서 영감을 받아 만들어졌습니다. 아래 그림은 이 라이브러리를 이용해 만든 간단한 샘플의 스크린샷입니다. 두 개의 정수를 배열로 만들어 루프를 돌면서 화면 좌상단에 출력하고 있습니다.

Sample Project : https://github.com/lifeisforu/NodeGraph/raw/master/Documents/NodeGraphCalculator.zip

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/NodeGraphCalculatorExample.png)

아래 그림에서 보이는 것처럼 노드는 3 개의 부분으로 나뉩니다; 노드 자체, 플로우( flow ) 포트, 프라퍼티( property ) 포트입니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/NodeParts.png)

* 플로우 포트는 노드간의 실행 흐름을 지정하기 위해서 사용됩니다. 서로 다른 방향을 가리키는 포트끼리만 연결될 수 있습니다. 예를 들어, 입력 포트는 출력 포트와 연결됩니다.
* 프라퍼티 포트는 노드간의 데이터 전송을 지정하기 위해서 사용됩니다. 서로 다른 방향을 가리키는 포트끼리만 연결될 수 있습니다. 예를 들어, 입력 포트는 출력 포트와 연결됩니다.

## Features

다음과 같은 기능을 지원합니다.

* FlowChart 생성/삭제.
* Node 생성/삭제.
* Node ViewModel 및 Style 지정.
* NodeFlowPort 생성/삭제.
* NodeFlowPort ViewModel 및 Style 지정.
* NodePropertyPort 생성/삭제.
* NodePropertyPort ViewModel 및 Style 지정.
* 기본형들에 대한 프라퍼티 에디터 지원( bool, byte, short, int, long, float, double, string, enum, Media.Color 등. 더 많은 타입 에디터를 추가할 것이고 커스텀 에디터를 지원할 계획을 가지고 있습니다 ).
* Connector 생성/삭제
* Connector ViewModel 및 Style 지정.
* Zoom & Pan 지원.
* 다양한 선택 모드 지원.
* 히스토리 지원( undo/redo ).
* XML 형식의 세이브/로드 지원.

## Install

먼저 프로젝트에서 마우스 오른쪽을 클릭해서 "Manage Nuget Packages..." 를 선택합니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/ManageNodeGraph.png)

그리고 나서 검색창에서 "nodegraph" 로 검색하고 "Install" 을 누릅니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/InstallNodeGraph.png)

그러면 다음과 같은 팝업이 뜨면서 "Lifeisforu.NodeGraph" 와 "PropertyTools.Wpf" 를 설치한다는 안내가 나옵니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/InstallNodeGraph2.png)

그러면 "References" 항목에 어셈블리들이 추가됩니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/InstallNodeGraph3.png)

## Controlling

### Connection

* Drag-Drop between ports : Connects.
* Ctrl + Left on port : Disconnects.

### Selection

* Left : Select node and deselect all.
* Ctrl + Left : XOR selection.
* Shift + Left : Additive selection.
* Alt + Left : Subtractive selection.

* Ctrl + Left Dragging : XOR selection.
* Shift + Left Dragging : Additive selection.
* Alt + Left Dragging: Subtractive selection.

* Ctrl + "A" : Select all nodes.

### Deletion

* "Delete" : Delete selected nodes.

### Zoom & Pan

* "F" : Focus selected nodes.
* "A" : Focus all nodes.
* Right Dragging on flowchart : Panning.

### History

* Ctrl + "Z" : Undo.
* Ctrl + "Y" : Redo.

## Class Diagram

NodeGraph 는 MVVM( Model-View-ViewModel ) 패턴을 지원합니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/NodeGraph_ClassDiagram.png)

모든 Model 클래스들은 각각의 애트리뷰트를 가지고 있습니다. 이에 대해서 나중에 자세하게 설명하겠지만, 모든 애트리뷰트는 ViewModel 을 재정의할 수 있게 되어 있습니다.

만약 특별한 ViewModel 이나 View 가 필요하지 않다면 새로운 클래스를 생성해서 애트리뷰트를 지정하는 것만으로 기본 외형 및 동작을 지정할 수 있습니다.

## FlowChartView 생성

FlowChartView 를 생성하는 것은 NodeGraph.dll 어셈블리를 프로젝트 참조에 포함시키는 것으로부터 시작됩니다. 이미 Nuget Manager 를 통해 다운로드를 받았다면, 이 작업은 필요하지 않습니다( 주의 : PropertyTools.Wpf 를 추가하는 것을 잊지 마세요 ).

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/NodeGraph_Reference.png)

다음으로 이를 추가하고자 하는 Visual 요소의 XAML 에서 네임스페이스를 추가해 줍니다. 위에서 봐서 알겠지만, Model, View, ViewModel 이라는 네임스페이스를 가지고 있기 때문에 그 중에 View 를 추가해 주시면 됩니다. 저의 경우에는 "ngv" 라는 이름으로 추가했습니다. 그리고 나서 FlowChartView 를 추가합니다.

<pre>
"NodeGraphSamples/MainWindow.xaml"

<code>&lt;Window x:Class="NodeGraphSamples.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:NodeGraphSamples"
	xmlns:ngv="clr-namespace:NodeGraph.View;assembly=NodeGraph"
        mc:Ignorable="d"
        Title="MainWindow" Height="450" Width="800"&gt;
    &lt;Grid&gt;
	&lt;ngv:FlowChartView DataContext="{Binding Path=FlowChartViewModel, 
                              RelativeSource={RelativeSource AncestorType={x:Type local:MainWindow}}}"/&gt;
    &lt;/Grid&gt;
&lt;/Window&gt;</code></pre>

## FlowChart 생성 및 바인딩

NodeGrpah 의 모든 모델 인스턴스들은 NodeGraphManager 를 통해서만 생성될 수 있습니다.

<pre>
"NodeGraphSamples/MainWindow.xaml.cs"

<code>public NodeGraph.ViewModel.FlowChartViewModel FlowChartViewModel
{
	get { return ( NodeGraph.ViewModel.FlowChartViewModel )GetValue( FlowChartViewModelProperty ); }
	set { SetValue( FlowChartViewModelProperty, value ); }
}
public static readonly DependencyProperty FlowChartViewModelProperty =
	DependencyProperty.Register( "FlowChartViewModel", typeof( NodeGraph.ViewModel.FlowChartViewModel ), 
	typeof( MainWindow ), new PropertyMetadata( null ) );

[ ... ]

private void MainWindow_Loaded( object sender, RoutedEventArgs e )
{
	NodeGraph.Model.FlowChart flowChart = NodeGraph.NodeGraphManager.CreateFlowChart( 
		false, Guid.NewGuid(), typeof( NodeGraph.Model.FlowChart ) );
	FlowChartViewModel = flowChart.ViewModel;

	[ ... ]
}</code></pre>

FlowChart 인스턴스를 생성하면 FlowChartViewModel 은 자동으로 생성되며 그것을 바인딩하면 됩니다.

NodeGraphManager.CreateFlowChart() 는 다음과 같이 정의되어 있습니다.

<pre>
"NodeGraph/NodeGraphManager.cs"

<code>/// &lt;summary&gt;
/// Create FlowChart with FlowChartViewModel.
/// &lt;/summary&gt;
/// &lt;param name="isDeserializing"&gt;Is in deserializing routine? 
/// If it is true, OnCreate() callback will not be called, otherwise OnPostLoad will be called.&lt;/param&gt;
/// &lt;param name="guid"&gt;Guid of this FlowChart.&lt;/param&gt;
/// &lt;param name="flowChartModelType"&gt;Type of FlowChart to be created.&lt;/param&gt;
/// &lt;returns&gt;Created FlowChart instance&lt;/returns&gt;
public static FlowChart CreateFlowChart( bool isDeserializing, Guid guid, Type flowChartModelType )</code></pre>

나머지 인자에 대해서는 나중에 설명하도록 하고, 세 번째 인자에 대해서 살펴 보도록 하겠습니다. 세 번째 인자는 FlowChart 의 타입을 지정합니다. 이것을 지정하는 것이 중요한 이유는 그 타입에 지정된 애트리뷰트로부터 ViewModel 을 획득하기 때문입니다.

예를 들어 기본 FlowChart 클래스는 다음과 같이 정의되어 있습니다.

<pre>
"NodeGraph/Model/FlowChart.cs"

<code>[FlowChart()]
public class FlowChart : ModelBase
{
    [ ... ]
}
</code></pre>

FlowChartAttribute 클래스는 다음과 같습니다.

<pre>
"NodeGraph/Model/FlowChartAttribute.cs"

<code>
[AttributeUsage( AttributeTargets.Class )]
public class FlowChartAttribute : Attribute
{
	public Type ViewModelType = typeof( FlowChartViewModel );

	public FlowChartAttribute()
	{
		if( !typeof( FlowChartViewModel ).IsAssignableFrom( ViewModelType ) )
			throw new ArgumentException( "ViewModelType of FlowChartAttribute must be subclass of FlowChartViewModel" );
	}
}</code></pre>

원한다면 ViewModelType 을 재정의할 수 있죠. CreateFlowChart() 는 애트리뷰트에서 ViewModel 을 가져다 쓰게 됩니다.

여기까지 하면 비어 있는 FlowChartView 가 생성됩니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/FlowChart_Empty.png)

## 노드 생성

이제 실제로 노드를 생성해야 하는데요, 현재까지는 노드를 생성할 수 있는 UI 가 없기 때문에 ContextMenu 를 통해서 생성해 보도록 하겠습니다.

먼저 ContextMenu 관련 이벤트 핸들러를 추가해 줍니다. NodeGraphManager 에는 4 종류의 이벤트가 있습니다; BuildFlowChartContextMenu, BuildNodeContextMenu, BuildFlowPortContextMenu, BuildPropertyPortContextMenu.

<pre>
"NodeGraphSamples/MainWindow.xaml.cs"

<code>private void MainWindow_Loaded( object sender, RoutedEventArgs e )
{
	[ ... ]

	NodeGraphManager.BuildFlowChartContextMenu += NodeGraphManager_BuildFlowChartContextMenu;
	NodeGraphManager.BuildNodeContextMenu += NodeGraphManager_BuildNodeContextMenu;
	NodeGraphManager.BuildFlowPortContextMenu += NodeGraphManager_BuildFlowPortContextMenu;
	NodeGraphManager.BuildPropertyPortContextMenu += NodeGraphManager_BuildPropertyPortContextMenu;

	[ ... ]
}</code></pre>

그리고 나서 NodeGraphManager_BuildFlowChartContextMenu 이벤트가 발생하면 아이템을 추가해 줍니다.

<pre>
"NodeGraphSamples/MainWindow.xaml.cs"

<code>List&lt;Type&gt; _NodeTypes = new List&lt;Type&gt;()
{
	typeof( Model.AutoOutputFlow ),
	typeof( Model.AutoInOutFlow ),
	typeof( Model.DynamicOutputFlow ),
	typeof( Model.AutoNodeProperty ),
	typeof( Model.DynamicNodeProperty ),
};

private Point _ContextMenuLocation;

private bool NodeGraphManager_BuildFlowChartContextMenu( object sender, BuildContextMenuArgs args )
{
	ItemCollection items = args.ContextMenu.Items;

	_ContextMenuLocation = args.ModelSpaceMouseLocation;

	items.Clear();

	foreach( var nodeType in _NodeTypes )
	{
		MenuItem menuItem = new MenuItem();

		var NodeAttrs = nodeType.GetCustomAttributes( typeof( NodeAttribute ), false ) as NodeAttribute[];
		if( 1 != NodeAttrs.Length )
			throw new ArgumentException( string.Format( "{0} must have NodeAttribute", nodeType.Name ) );

		menuItem.Header = "Create " + NodeAttrs[ 0 ].Header;
		menuItem.CommandParameter = nodeType;
		menuItem.Click += FlowChart_ContextMenuItem_Click;
		items.Add( menuItem );
	}

	return ( 0 < items.Count );
}
</code></pre>

위의 코드 조각에서 _NodeTypes 에 들어 간 타입들은 제가 미리 만들어 놓은 노드들입니다. 코드의 동작은 단순합니다. _NodeTypes 를 돌면서 각 타입으로부터 NodeAttribute 애트리뷰트를 획득합니다. 노드 애트리뷰트에는 노드의 외형 정보들이 들어 있는데, 그 중에서 Header 문자를 가지고 와서 메뉴아이템의 Header 내용으로 채웁니다. 그리고 CommandParameter 로 노드의 타입을 넘기죠. 나중에 클릭하면 그 타입의 노드를 생성하기 위함입니다. _ContextMenuLocation 은 노드의 생성 위치를 저장합니다.

그러면 마우스 오른쪽을 클릭했을 때 다음과 같이 ContextMenu 가 뜨는 것을 확인할 수 있습니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/FlowChart_ContextMenu_Open.png)

"Create AutoOutputFlow" 아이템을 클릭하면 발생하는 일에 대해서 알아 보도록 하겠습니다.

<pre>
"NodeGraphSamples/MainWindow.xaml.cs"

<code>protected virtual void FlowChart_ContextMenuItem_Click( object sender, RoutedEventArgs e )
{
	MenuItem menuItem = sender as MenuItem;
	Type nodeType = menuItem.CommandParameter as Type;

	NodeGraph.View.FlowChartView flowChartView = FlowChartViewModel.View;

	Node node = NodeGraphManager.CreateNode(
		false, Guid.NewGuid(), FlowChartViewModel.Model, nodeType,
		_ContextMenuLocation.X, _ContextMenuLocation.Y, 0 );
}</code></pre>

앞에서 언급했듯이 모든 Model 인스턴스들은 NodeGraphManager 를 통해서 생성됩니다. 여기에서는 NodeGraphManager.CreateNode() 메서드를 호출합니다.

이 메서드의 정의는 다음과 같습니다.

<pre>
"NodeGraph/NodeGraphManager.cs"

<code>
/// &lt;summary&gt;
/// Create Node with NodeViewModel.
/// &lt;/summary&gt;
/// &lt;param name="isDeserializing"&gt;Is in deserializing routine? 
/// If it is true, OnCreate() callback will not be called, otherwise OnPostLoad will be called.
/// If it is true, Node's attribute will not be evaluated. That means flows and properties will not be created automatically by attributes.
/// All flows and properties will be created during deserialization process.&lt;/param&gt;
/// &lt;param name="guid"&gt;Guid for this Node.&lt;/param&gt;
/// &lt;param name="flowChart"&gt;Owner FlowChart.&lt;/param&gt;
/// &lt;param name="nodeType"&gt;Type of this node.&lt;/param&gt;
/// &lt;param name="x"&gt;Location along X axis( Canvas.Left ).&lt;/param&gt;
/// &lt;param name="y"&gt;Location along Y axis( Canvas.Top )&lt;/param&gt;
/// &lt;param name="ZIndex"&gt;Z index( Canvas.ZIndex ).&lt;/param&gt;
/// &lt;param name="nodeViewModelTypeOverride"&gt;NodeViewModel to override.&lt;/param&gt;
/// &lt;param name="flowPortViewModelTypeOverride"&gt;FlowPortViewModel to override.&lt;/param&gt;
/// &lt;param name="propertyPortViewModelTypeOverride"&gt;PropertyPortViewmodel to override.&lt;/param&gt;
/// &lt;returns&gt;Created node instance.&lt;/returns&gt;
public static Node CreateNode( bool isDeserializing, Guid guid, FlowChart flowChart, 
    Type nodeType, double x, double y, int ZIndex,
    Type nodeViewModelTypeOverride = null, Type flowPortViewModelTypeOverride = null, 
    Type propertyPortViewModelTypeOverride = null )</code></pre>

여기에서는 Node 의 타입과 함께 XXXOverride 라는 타입들도 받고 있는데요, Node 의 경우에는 ViewModel 만을 갱신하는 경우가 많이 있을 것이라고 예상했기 때문에 추가적으로 타입들을 받고 있습니다. 이것의 예에 대해서는 나중에 설명하도록 하겠습니다.

위에서 노드의 위치를 결정하기 위해서 MatrixInv 를 사용하는 것을 보실 수 있습니다. 마우스 위치가 ViewSpace 에서의 위치이기 때문입니다. 이러한 코드는 좀 난잡한데요, 나중에 NodeGraphManager.CreateNodeViewSpace() 와 같은 메서드를 추가할 계획입니다.

어쨌든 "Create AutoOutputFlow" 를 클릭하면 AutoOutputFlow 라는 이름을 노드 클래스의 인스턴스를 생성한다는 것을 알 수 있습니다. 

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/FlowChart_ContextMenu_Click.png)

그 클래스는 어떻게 구현되어 있는지 살펴 보죠.

<pre>
"NodeGraphSample/Model/AutoOutputFlow"

<code>[Node()]
[NodeFlowPort( "Output", "", false )]
public class AutoOutputFlow : Node
{
	#region Constructor

	/// <summary>
	/// Never call this constructor directly. Use Node.Create() method.
	/// </summary>
	public AutoOutputFlow( Guid guid, FlowChart flowChart ) : base( guid, flowChart )
	{
		Header = "AutoInOutFlow";
		HeaderBackgroundColor = Brushes.Maroon;
	}

	#endregion // Constructor
}</code></pre>

엄청나게 단순합니다!!! 애트리뷰트 두 개와 생성자 하나로 구성되어 있습니다. 사용자가 해야 할 일은 클래스를 정의하는 것 뿐입니다.

생성자에서는 헤더, 배경 색상, 폰트 색상등을 설정할 수 있으며, 애트리뷰트에서는 ViewModel 을 지정할 수도 있습니다.

<pre>
"NodeGraph/Model/NodeAttribute"

<code>[AttributeUsage( AttributeTargets.Class | AttributeTargets.Struct | AttributeTargets.Enum )]
public class NodeAttribute : Attribute
{
	public Type ViewModelType = typeof( NodeViewModel );

	public NodeAttribute()
	{
		if( !typeof( NodeViewModel ).IsAssignableFrom( ViewModelType ) )
			throw new ArgumentException( "ViewModelType of NodeAttribute must be subclass of NodeViewModel" );
	}
}
</code></pre>

## FlowPort 생성

AutoOutputFlow 노드에는 Output FlowPort 가 하나 있습니다. 이는 NodeFlowPortAttribute 애트리뷰트를 추가하면 자동으로 추가됩니다. 이는 다음과 같습니다.

<pre>
"NodeGraph/Model/NodeFlowPortAttribute.cs"

<code>[AttributeUsage( AttributeTargets.Class | AttributeTargets.Struct | AttributeTargets.Enum, AllowMultiple = true ) ]
public class NodeFlowPortAttribute : NodePortAttribute
{
	public Type ViewModelType = typeof( NodeFlowPortViewModel );

	public NodeFlowPortAttribute( string name, string displayName, bool isInput ) : base( displayName, isInput )
	{
		Name = name;
		AllowMultipleInput = true;
		AllowMultipleOutput = false;

		if( !typeof( NodeFlowPortViewModel ).IsAssignableFrom( ViewModelType ) )
			throw new ArgumentException( "ViewModelType of NodeFlowPortAttribute must be subclass of NodeFlowPortViewModel" );
	}
}</code></pre>

NodeFlowPortAttribute 는 NodePortAttribute 를 상속하고 있는데요, 이는 포트의 공통적인 외형 및 동작을 기술합니다.

<pre>
"NodeGraph/Model/NodePortAttribute.cs"

<code>[AttributeUsage( AttributeTargets.Class | AttributeTargets.Struct | AttributeTargets.Enum )]
public class NodePortAttribute : Attribute
{
	public string Name = string.Empty;
	public string DisplayName = string.Empty;
	public bool IsInput = false;
	public bool AllowMultipleInput = false;
	public bool AllowMultipleOutput = false;
	public bool IsPortEnabled = true;
	public bool IsEnabled = true;

	public NodePortAttribute( string displayName, bool isInput )
	{
		DisplayName = displayName;
		IsInput = isInput;
	}
}</code></pre>

## PropertyPort 생성

이제 PropertyPort 를 가진 노드도 하나 생성해 보도록 하겠습니다. "Create AutoNodeProperty" 를 클릭하면 다음과 같은 노드가 생성됩니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/AutoNodeProperty.png)

아마도 예상하고 계시겠지만, 이 역시 단순하게 애트리뷰트를 추가함으로써 이루어집니다.

<pre>
"NodeGraphSamples/Model/AutoNodeProperty.cs"

<code>[Node()]
[NodeFlowPort( "Input", "", true )]
[NodeFlowPort( "Output", "", false )]
public class AutoNodeProperty : Node
{
	#region Input Properties

	[NodePropertyPort( "Input 0", typeof( double ), true, DefaultValue = 0.0 )]
	public double InputValue0;

	[NodePropertyPort( "Input 1", typeof( double ), true, DefaultValue = 0.0 )]
	public double InputValue1;

	#endregion // Input Properteis

	#region Output Properties

	[NodePropertyPort( "Output 0", typeof( double ), false, DefaultValue = 0.0 )]
	public object OutputValue0;

	[NodePropertyPort( "Output 1", typeof( double ), false, DefaultValue = 0.0 )]
	public object OutputValue1;

	[NodePropertyPort( "Output 2", typeof( double ), false, DefaultValue = 0.0 )]
	public object OutputValue2;

	#endregion // Output Properties

	#region Constructor

	/// <summary>
	/// Never call this constructor directly. Use Node.Create() method.
	/// </summary>
	public AutoNodeProperty( Guid guid, FlowChart flowChart, bool allowCircularConnection ) : base( guid, flowChart, allowCircularConnection )
	{
		Header = "AutoInOutFlow";
		HeaderBackgroundColor = Brushes.DarkBlue;
	}

	#endregion // Constructor
}</code></pre>

NodePropertyPortAttribute 는 NodePortAttribute 를 상속하며, 다음과 같이 정의되어 있습니다.

<pre>
"NodeGraphSamples/Model/NodePropertyPortAttribute.cs"

<code>[AttributeUsage( AttributeTargets.Field | AttributeTargets.Property )]
public class NodePropertyPortAttribute : NodePortAttribute
{
	public Type Type;
	public Type ViewModelType = typeof( NodePropertyPortViewModel );
	public object DefaultValue;

	public NodePropertyPortAttribute( string displayName, Type type, bool isInput ) : base( displayName, isInput )
	{
		Type = type;
		IsInput = isInput;
		AllowMultipleInput = false;
		AllowMultipleOutput = true;

		if( !typeof( NodePropertyPortViewModel ).IsAssignableFrom( ViewModelType ) )
			throw new ArgumentException( "ViewModelType of NodePropertyAttribute must be subclass of NodePropertyPortViewModel" );
	}
}</code></pre>

## 동적 Flow Port 생성

위에서는 애트리뷰트를 통해 정적으로 FlowPort 를 생성하는 것에 대해 소개했지만, 동적으로 FlowPort 를 생성할 수도 있습니다. "Create DynmaicOutputFlow" 를 클릭하면 다음과 같은 노드가 생성됩니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/DynmaicOutputFlow.png)

애트리뷰트를 통해 정적으로 2 개의 FlowPort 를 생성했고, 1 개의 포트( DynamicMulipleOutput )는 포트는 동적으로 생성했습니다.

<pre>
"NodeGraphSamples/Model/DynamicOutputFlow.cs"

<code>[Node( "DynamicOutputFlow", HeaderBackgroundColor = "Maroon", HeaderFontColor = "White" )]
[NodeFlowPort( "Input", "AutoInput", true )]
[NodeFlowPort( "Output", "AutoOutput", false )]
public class DynamicOutputFlow : Node
{
	[ ... ]
	
	#region Overrides Node

	public override void OnCreate()
	{
		base.OnCreate();

		NodeGraphManager.CreateNodeFlowPort( false, Guid.NewGuid(), this, "Output2", "DynamicMultipleOutput", false, false, true );
	}

	#endregion // Overrides Node.
}</code></pre>

OnCreate() 에서 NodeGraphManager.CreateNodeFlowPort() 를 호출해 포트를 생성하는 것을 보실 수 있습니다. 대부분의 파라미터는 애트리뷰트의 멤버 필드들과 동일합니다.

<pre>
"NodeGraph/NodeGraphManager.cs"

<code>/// &lt;summary&gt;
/// Create NodeFlowPort with NodeFlwoPortViewModel.
/// &lt;/summary&gt;
/// &lt;param name="isDeserializing"&gt;Is in deserializing routine? 
/// If it is true, OnCreate() callback will not be called, otherwise OnPostLoad will be called.&lt;/param&gt;
/// &lt;param name="guid"&gt;Guid for this port.&lt;/param&gt;
/// &lt;param name="node"&gt;Owner of this port.&lt;/param&gt;
/// &lt;param name="name"&gt;Name of port.&lt;/param&gt;
/// &lt;param name="displayName"&gt;Display name of port.&lt;/param&gt;
/// &lt;param name="isInput"&gt;Is input port?&lt;/param&gt;
/// &lt;param name="allowMultipleInput"&gt;Multiple inputs are allowed for this port?&lt;/param&gt;
/// &lt;param name="allowMultipleOutput"&gt;Multiple outputs are allowed for this port?&lt;/param&gt;
/// &lt;param name="portViewModelTypeOverride"&gt;ViewModelType to override.&lt;/param&gt;
/// &lt;returns&gt;Created NodeFlwoPort instance.&lt;/returns&gt;
public static NodeFlowPort CreateNodeFlowPort( bool isDeserializing, Guid guid, Node node, string name, 
    string displayName, bool isInput, bool allowMultipleInput, bool allowMultipleOutput, 
    Type portViewModelTypeOverride = null )</code></pre>

## 동적 PropertyPort 생성

PropertyPort 역시 동적으로 생성하는 것이 가능합니다. "Create DynamicNodeProperty" 를 클릭하면 다음과 같은 노드가 생성됩니다.

![](https://github.com/lifeisforu/NodeGraph/raw/master/Documents/Images/DynmaicNodeProperty.png)

1 개의 동적 input PropertyNode 와 1 개의 동적 output PropertyNode 가 생성되어 있습니다.

<pre>
"NodeGraphSamples/Model/DynamicNodeProperty.cs"

<code>public struct MyStruct
{
	public bool Bool;
	public int Int32;
	public double Double;
};

[Node()]
[NodeFlowPort( "Input", "", true )]
[NodeFlowPort( "Output", "", false )]
public class DynamicNodeProperty : Node
{
	[ ... ]

	#region Overrides Node

	public override void OnCreate()
	{
		base.OnCreate();

		NodeGraphManager.CreateNodePropertyPort(
			false, Guid.NewGuid(), this, "Input1", "Dynamic Input 1", true, false, false, 
			typeof( double ), 0.0 );

		NodeGraphManager.CreateNodePropertyPort(
			false, Guid.NewGuid(), this, "Output2", "Dynamic Output 2", false, false, true, 
			typeof( MyStruct ), new MyStruct() );
	}

	#endregion // Overrides Node
}</code></pre>

NodeGraphManager.CreateNodePropertyPort() 를 통해서 노드를 생성하는 것을 확인할 수 있습니다.

<pre>
"NodeGraph/NodeGraphManager.cs"

<code>/// &lt;summary&gt;
/// Create PropertyPort with PropertyPortViewModel.
/// &lt;/summary&gt;
/// &lt;param name="isDeserializing"&gt;Is in deserializing routine? 
/// If it is true, OnCreate() callback will not be called, otherwise OnPostLoad will be called.&lt;/param&gt;
/// &lt;param name="guid"&gt;Guid for this port.&lt;/param&gt;
/// &lt;param name="node"&gt;Owner of this port.&lt;/param&gt;
/// &lt;param name="name"&gt;Name of port.&lt;/param&gt;
/// &lt;param name="displayName"&gt;Display name of port.&lt;/param&gt;
/// &lt;param name="isInput"&gt;Is input port?&lt;/param&gt;
/// &lt;param name="allowMultipleInput"&gt;Multiple inputs are allowed for this port?&lt;/param&gt;
/// &lt;param name="allowMultipleOutput"&gt;Multiple outputs are allowed for this port?&lt;/param&gt;
/// &lt;param name="valueType"&gt;Type of property value.&lt;/param&gt;
/// &lt;param name="defaultValue"&gt;Default property value.&lt;/param&gt;
// &lt;param name="portViewModelTypeOverride"&gt;ViewModelType to override.&lt;/param&gt;
/// &lt;returns&gt;Created NodePropertyPort instance.&lt;/returns&gt;
public static NodePropertyPort CreateNodePropertyPort( bool isDeserializing, Guid guid, Node node, string name, 
    string displayName, bool isInput, bool allowMultipleInput, bool allowMultipleOutput, 
    Type valueType, object defaultValue, Type portViewModelTypeOverride = null )</code></pre>


## 정리

NodeGraph 의 요소들은 Model-View-ViewModel 로 나뉘어 있습니다. 모든 Model 인스턴스는 NodeGraphManager 를 통해서 생성되며, 이 때 ViewModel 이 같이 생성됩니다. 그리고 ViewModel 에 의해 View 가 결정됩니다.

Model 클래스는 ViewModel 의 타입을 지정할 수 있으며, 외형 정보는 애트리뷰트를 통해서 정적으로 결정되거나 NodeGraphManager 의 메서드를 호출함으로써 동적으로 결정될 수 있습니다.