## 🗺️ 지도에서 타임라인을 보여주자

<img width="300" src="https://github.com/boostcampwm2023/iOS07-traveline/assets/51712973/233a4f84-3f38-40af-9b7b-81ae3a9f239b">

<img width="300" src="https://github.com/boostcampwm2023/iOS07-traveline/assets/51712973/ae78992b-6057-4e6c-9388-42b62ee49789">

<br>
<br>


traveline 서비스에는 타임라인 화면에서 지도로 보기를 누르면 지도에서 해당 일자의 타임라인을 보여주는 기능이 있습니다.  

지도에서 타임라인 장소의 위치에 마커를 표시하고, 마커를 선택하면 해당 위치의 타임라인 카드가 노출됩니다.  

그리고 해당 타임라인 카드를 선택하면 타임라인의 상세 글을 확인할 수 있는 흐름이에요!

<br>

## 🤔 어떤 지도를 쓸까?
저희는 위 기능을 구현하기 위해 지도를 사용하게 되었는데요,  
지도에서 큰 Interaction이 많지 않고, 장소에 마커와 해당 장소의 정보만 가지고 있을 수 있으면 되었기 때문에  
비교적 가볍게 사용할 수 있고, Annotation을 이용해 정보를 저장할 수 있는 MapKit을 선택하게 되었습니다 😉

<br>

## 📍 TLMarkerAnnotation 만들기
타임라인 장소마다 해당 위,경도에 마커를 찍어주고, 해당 마커를 선택했을 때 타임라인 카드를 노출하고 다시 선택 시 상세 화면으로 이동하기 위해  
TLMarkerAnnotation에 정보를 가지고 있게 했습니다.

~~~swift
final class TLMarkerAnnotation: NSObject, MKAnnotation {
    
    let cardInfo: TimelineCardInfo

    @objc dynamic var coordinate: CLLocationCoordinate2D
    
    init(cardInfo: TimelineCardInfo, coordinate: CLLocationCoordinate2D) {
        self.cardInfo = cardInfo
        self.coordinate = coordinate
    }
    
}
~~~

## 🚨


