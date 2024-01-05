# 현재 비긴, 비건

## 비긴, 비건 Achitecture
<img width="644" src="https://github.com/DEPthes/2nd-MVP-BeginVegan-Client/assets/32347874/e67a166a-fd51-4870-8b2c-04198c3cc4e3">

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

# 비긴, 비건의 문제점

## MVP Pattern 적용 실패

### MVP의 권장되지 않는 사용법
* Model(MagazineRetrofitInterface)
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
* View (MagazineInterface)
```kotlin
interface MagazineInterface {
    fun onGetMagazineTwoListSuccess(response: MagazineTwoResponse)
    fun onGetMagazineTwoListFailure(message: String)

    fun onPostMagazineDetailSuccess(response: MagazineDetailResponse)
    fun onPostMagazineDetailFailure(message: String)
}
```
* Presenter (MagazineService)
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





