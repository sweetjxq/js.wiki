# ****for循环中嵌套异步请求，由于每个请求执行的时间是不一样的，就会导致出现返回数据不是按照数组的先后顺序
如下：

function forTest(){
	for(var i=0; i<10; i++){
		(function(j){
			setTimeout(function(){
				console.log("第"+(j+1)+"次循环");
			}, Math.random() * 3000);
		}(i));
	}
}
forTest();
结果

//第5次循环
//第10次循环
//第2次循环
//第3次循环
//第7次循环
//第9次循环
//第8次循环
//第6次循环
//第4次循环
//第1次循环


# 解决办法，采用递调用来处理

function recurTest(j, length){
		setTimeout(function(){
			console.log("第"+(j+1)+"次循环");
			if(++j < length){
				recurTest(j, length);
			}
		}, Math.random() * 3000);
}
recurTest(0, 10);
//第1次循环
//第2次循环
//第3次循环
//第4次循环
//第5次循环
//第6次循环
//第7次循环
//第8次循环
//第9次循环
//第10次循环

