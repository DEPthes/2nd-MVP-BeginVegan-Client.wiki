# 💻 비긴, 비건의 초기 설계 및 구조
## 비긴, 비건 Achitecture
* 초기 설계시 선택한 Architecture
<img width="851"  src="https://github.com/DEPthes/2nd-MVP-BeginVegan-Client/assets/32347874/d8b5c16e-57a0-48d2-986d-ee0b515e647e">

* 현재 비긴, 비건의 Architecture
<img width="851" src="https://github.com/DEPthes/2nd-MVP-BeginVegan-Client/assets/32347874/7e6071c4-00a7-4978-9cc1-fc703dc54c10">



## 비긴, 비건 File Structure
```
📂 com.example.beginvegan
 ┣ 📂config
 ┣ 📂src
 ┃ ┣ 📂data
 ┃ ┃ ┣ 📂api
 ┃ ┃ ┗ 📂model
 ┃ ┃ ┃ ┣ 📂auth
 ┃ ┃ ┃ ┣ 📂magazine
 ┃ ┃ ┃ ┣ 📂recipe
 ┃ ┃ ┃ ┣ 📂restaurant
 ┃ ┃ ┃ ┣ 📂review
 ┃ ┃ ┃ ┣ 📂user
 ┃ ┗ 📂ui
 ┃ ┃ ┣ 📂adapter
 ┃ ┃ ┃ ┣ 📂home
 ┃ ┃ ┃ ┣ 📂map
 ┃ ┃ ┃ ┣ 📂profile
 ┃ ┃ ┃ ┗ 📂recipe
 ┃ ┃ ┗ 📂view
 ┃ ┃ ┃ ┣ 📂home
 ┃ ┃ ┃ ┣ 📂login
 ┃ ┃ ┃ ┣ 📂main
 ┃ ┃ ┃ ┣ 📂map
 ┃ ┃ ┃ ┃ ┣ 📂restaurant
 ┃ ┃ ┃ ┣ 📂profile
 ┃ ┃ ┃ ┣ 📂recipe
 ┃ ┃ ┃ ┗ 📂test
 ┗ 📂util
```

# ⚠️ 비긴, 비건의 문제점

## 📌 MVP의 권장되지 않는 사용법

### 역할의 분리
```
MVP 패턴의 경우 View, Presenter, Model의 역할이 분리되어야 합니다.

현재 MagazineService에서는 Model의 역할과 Presenter의 역할이 혼합되어 있습니다. 

MagazinService가 네트워크 호출을 직접 처리하고, 성공여부에 따라 View interface를 직접 호출하는 형태입니다. 

MagazineService에서 View, Model이 직접 상호작용하므로 MVP 패턴에 적합하지 않습니다.

추가적으로 SOLID 원칙중 단일 책임의 원칙을 따르지 않고 있습니다.
```

<img width="1011" alt="image" src="https://github.com/DEPthes/2nd-MVP-BeginVegan-Client/assets/32347874/6fc73765-0e66-43d0-99e0-e6e9740c9eb6">

### 일부 코드 (Magazine)


* MagazineRetrofitInterface (Model의 해당 하는 부분)

```kotlin
interface MagazineRetrofitInterface {

    @GET("/api/v1/magazines/random-magazine-list")
    fun getMagazineTwoList(
        @Header("Authorization") accessToken: String?,
    ): Call<MagazineTwoResponse>

    @POST("/api/v1/magazines/magazine-detail")
    fun postMagazineDetail(
        @Header("Authorization") accessToken: String?,
        @Body id: Int
    ): Call<MagazineDetailResponse>
}
```


* MagazineInterface (View Interface, View 해당 부분) 

 ```kotlin
interface MagazineInterface {
    fun onGetMagazineTwoListSuccess(response: MagazineTwoResponse)
    fun onGetMagazineTwoListFailure(message: String)

    fun onPostMagazineDetailSuccess(response: MagazineDetailResponse)
    fun onPostMagazineDetailFailure(message: String)
}
```

* MagazineService (Presenter의 역할을 수행하지만, Model의 역할도 수행함)

```kotlin
class MagazineService(val magazineInterface: MagazineInterface) {
    private val magazineRetrofitInterface: MagazineRetrofitInterface = ApplicationClass.sRetrofit.create(MagazineRetrofitInterface::class.java)

    fun tryGetMagazineTwoList(){
        magazineRetrofitInterface.getMagazineTwoList(ApplicationClass.xAccessToken).enqueue(object: Callback<MagazineTwoResponse>{
            override fun onResponse(
                call: Call<MagazineTwoResponse>,
                response: Response<MagazineTwoResponse>
            ) {
                if(response.code() == 200){
                    magazineInterface.onGetMagazineTwoListSuccess(response.body() as MagazineTwoResponse)
                }else{
                    try{
                        val gson = Gson()
                        val errorResponse =
                            gson.fromJson(response.errorBody()?.string(), ErrorResponse::class.java)
                        magazineInterface.onGetMagazineTwoListFailure(errorResponse.message)
                    }catch(e:Exception){
                        magazineInterface.onGetMagazineTwoListFailure(e.message?:"통신 오류")
                    }
                }
            }

            override fun onFailure(call: Call<MagazineTwoResponse>, t: Throwable) {
                magazineInterface.onGetMagazineTwoListFailure(t.message?:"통신 오류")
            }

        })
    }

    fun tryPostMagazineDetail(magazineId: Int){
        magazineRetrofitInterface.postMagazineDetail(ApplicationClass.xAccessToken,magazineId).enqueue(object: Callback<MagazineDetailResponse>{
            override fun onResponse(
                call: Call<MagazineDetailResponse>,
                response: Response<MagazineDetailResponse>
            ) {
                if(response.code() == 200){
                    magazineInterface.onPostMagazineDetailSuccess(response.body() as MagazineDetailResponse)
                }else{
                    try{
                        val gson = Gson()
                        val errorResponse =
                            gson.fromJson(response.errorBody()?.string(), ErrorResponse::class.java)
                        magazineInterface.onPostMagazineDetailFailure(errorResponse.message)
                    }catch(e:Exception){
                        magazineInterface.onPostMagazineDetailFailure(e.message?:"통신 오류")
                    }
                }
            }

            override fun onFailure(call: Call<MagazineDetailResponse>, t: Throwable) {
                magazineInterface.onPostMagazineDetailFailure(t.message?:"통신 오류")
            }

        })
    }

}
```

## 📌 UI 클래스 내에 너무나 많은 책임

### UI 로직과 데이터 처리의 결합
```
현재 "비긴, 비건"은 "홈 화면", "레시피", "비건 맵", "프로필" 이렇게 대표적인 UI 4가지가 있습니다.

각 UI 클래스에서는 데이터를 처리하고, UI 로직을 처리함으로써 너무나도 많은 책임을 지고 있습니다.

이렇게 구현할 경우 테스트와 유지보수 측면에서 어려움을 겪는다는 것을 알게되었습니다.

예를 들어 "비건 맵"에 대한 "VeganMapFragment" 에서는 "지도 및 초기화 설정", "식당 데이터 처리", "하단 시트 관리" 기능들이 포함 되어있습니다.

이 기능들은 UI에 표시되는 데이터를 가져오고 데이터를 가져온 후, 데이터를 처리하고, UI에 데이터를 표시하고 있습니다.

이로인해 많은 코드양으로 인한 가독성이 떨어지고, 단위 테스트가 힘들어지며, 안드로이드 공식문서에서 권장하는 아키텍처 가이드를 위반하고 있습니다.

```
### 일부코드 (VeganMap)
```kotlin
..
    override fun onAttach(context: Context) {
        super.onAttach(context)
        mContext = context
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        if (arguments != null) {
            val data = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
                arguments?.getSerializable(RECOMMENDED_RESTAURANT, NearRestaurant::class.java)
            } else {
                arguments?.getSerializable(RECOMMENDED_RESTAURANT) as? NearRestaurant
            }
            if (data != null) {
                recommendRestaurantData = data
                recommendRestaurantTrigger = false
            }
        }
    }
..
    override fun init() {
        showLoadingDialog(requireContext())
        initializeMapView()
        binding.veganmapBottomSheet.clBottomSheet.maxHeight = getBottomSheetDialogDefaultHeight()
        RestaurantFindService(this).tryPostFindRestaurant(
            Coordinate(
                ApplicationClass.xLatitude,
                ApplicationClass.xLongitude
            )
        )
    }
    private fun initializeMapView() {
        mapView = MapView(this@VeganMapFragment.activity)
        binding.mvVeganMap.addView(mapView)
        bottomSheetBehavior = BottomSheetBehavior.from(binding.veganmapBottomSheet.clBottomSheet)
        mapView.setMapCenterPointAndZoomLevel(
            MapPoint.mapPointWithGeoCoord(
                ApplicationClass.xLatitude.toDouble(),
                ApplicationClass.xLongitude.toDouble()
            ), 4, true
        )
        mapView.currentLocationTrackingMode =
            MapView.CurrentLocationTrackingMode.TrackingModeOnWithHeadingWithoutMapMoving
        mapView.setOnTouchListener { _, _ ->
            if (bottomSheetBehavior.state != STATE_COLLAPSED) {
                bottomSheetBehavior.state = STATE_COLLAPSED
            }
            false
        }

    }
    private fun getBottomSheetDialogDefaultHeight(): Int {
        return getWindowHeight() * 70 / 100
    }

    private fun getWindowHeight(): Int {
        val displayMetrics = DisplayMetrics()
        (context as Activity?)!!.windowManager.defaultDisplay.getMetrics(displayMetrics)
        return displayMetrics.heightPixels
    }
    private fun setMapViewRestaurantMarker() {
        dataList.forEachIndexed { index, info ->
            val marker = MapPOIItem().apply {
                itemName = info.name
                mapPoint = MapPoint.mapPointWithGeoCoord(
                    info.latitude.toDouble(),
                    info.longitude.toDouble()
                )
                userObject = dataList[index]
                markerType = MapPOIItem.MarkerType.CustomImage
                tag = index
                customImageResourceId = R.drawable.marker_spot
                isShowCalloutBalloonOnTouch = false
            }
            mapView.addPOIItem(marker)
        }
        mapView.setPOIItemEventListener(this)
    }


    private fun setBottomSheetRVAdapter() {
        binding.veganmapBottomSheet.rvBottomSheetRestaurantList.adapter = bottomSheetAdapter
        binding.veganmapBottomSheet.rvBottomSheetRestaurantList.layoutManager =
            LinearLayoutManager(mContext)
        bottomSheetAdapter.setOnItemClickListener(object :
            VeganMapBottomSheetRVAdapter.OnItemClickListener {
            override fun onItemClick(v: View, data: NearRestaurant, position: Int) {
                moveRestaurantDetail(data)
            }
        })
        bottomSheetBehavior.state = STATE_HALF_EXPANDED
    }

    private fun setAdapterBottomSheet() {
        bottomSheetAdapter = VeganMapBottomSheetRVAdapter(mContext!!, dataList)
        setBottomSheetRVAdapter()
    }

    private fun setAdapterSingleBottomSheet(data: NearRestaurant) {
        var selectedRestaurant: ArrayList<NearRestaurant> = arrayListOf()
        selectedRestaurant.add(data)
        bottomSheetAdapter = VeganMapBottomSheetRVAdapter(mContext!!, selectedRestaurant)
        mapView.setMapCenterPoint(
            MapPoint.mapPointWithGeoCoord(
                data.latitude.toDouble(),
                data.longitude.toDouble()
            ), true
        )
        setBottomSheetRVAdapter()
    }

    private fun moveRestaurantDetail(data: NearRestaurant) {
        parentFragmentManager.setFragmentResult(RESTAURANT_ID, bundleOf(RESTAURANT_ID to data.id))
        parentFragmentManager.beginTransaction().hide(this@VeganMapFragment)
            .add(R.id.fl_main, RestaurantDetailFragment()).addToBackStack(null).commit()
    }

    override fun onPOIItemSelected(p0: MapView?, p1: MapPOIItem?) {
        setAdapterSingleBottomSheet(p1?.userObject as NearRestaurant)
    }

    override fun onPostFindRestaurantSuccess(response: RestaurantFindResponse) {
        dataList = ArrayList(response.information)
        setMapViewRestaurantMarker()
        if (recommendRestaurantTrigger) {
            setAdapterBottomSheet()
        } else {
            setAdapterSingleBottomSheet(recommendRestaurantData)
        }
        dismissLoadingDialog()
    }

    override fun onPostFindRestaurantFailure(message: String) {
        Log.d("onPostFindRestaurantFailure", message)
    }


}
```