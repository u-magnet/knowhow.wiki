## [Angular.js公式Tutorial](https://docs.angularjs.org/tutorial/step_00)を見ながら勉強してる

##### 5章

> 
//phonecatApp.controller('PhoneListCtrl', ['$scope', '$http', function($scope, $http){  
phonecatApp.controller('PhoneListCtrl', function($scope, $http){  
  $http.get('phones/phones.json').success(function(data){  
    $scope.phones = data;  
  });   
  $scope.orderProp = 'age';  
});  

L.1, 2のコメントアウトを入れ替えても動くし、文字列にしてるし、引数の順番を入れ替えたりしても動くから何なんだろうと思って調べた。  
[参考：AngularJSのDIの仕組み、minify対策は覚えておこう！](http://qiita.com/kawaz/items/363f430d21ec729f1b7d)  

* なんで引数の順番を入れ替えてもいいの？ → AngularにDI(Dependency Injection)って機能があって、変数を一度、「文字列として」扱ってるから。きもい
* なんで配列で渡さなくていいの？ → minify(ファイル圧縮)対策で文字列として渡してるだけで機能的には不要だから  
* なんで文字列で渡すの？ → 同上  

