memmove作用     
将原地址中内容拷贝到目标地址中   
memmove实现原理  
1、当原内存的首地址等于目标内存的首地址时，不需进行拷贝.  
2、当原内存的首地址大于目标内存的首地址时，进行正向拷贝     
3、当原内存的首地址小于目标内存的首地址时，进行反向拷贝  
![](/Users/miaohaiyan/Desktop/github-image/WechatIMG334.jpeg)
```void *memmove(void* dest, const void*src,size_t n){
    char *d = (char* )dest;
    const char *s = (const char*)src;
    if (s>d){ // 当原内存的首地址大于目标内存的首地址时，进行正向拷贝
        while (n--)
        *d++ = *s++;
    }else if (s<d){ //当原内存的首地址小于目标内存的首地址时，进行反向拷贝
        d= d+n-1;
        s= s+n-1;
        while (n--)
        *d-- = *s--;
    }else{
        //当原内存的首地址等于目标内存的首地址时，不需进行拷贝
    }
    
    return dest;
}
```