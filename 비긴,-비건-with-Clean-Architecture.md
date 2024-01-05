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

현재 MagazineService에서는 Model과 Presenter의 역할이 혼합되어 있습니다. 

MagazinService가 네트워크 호출을 직접 처리하고, 성공여부에 따라 View interface를 직접 호출하는 형태입니다. 

Presenter의 역할이 애매하고 View, Model이 직접 상호작용하므로 MVP 패턴의 권장되지 않는 방법입니다. 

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
