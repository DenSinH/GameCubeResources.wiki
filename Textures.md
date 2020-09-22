After getting shapes on screen it's time to start on textures. Having never worked with textures before, this is kind of a daunting task. I decided to check out how textures are loaded in the `texture.c` demo I have uploaded in this repo.

The demo makes a `GXTexObj` that it stores all the texture data in it seemed. Looking at the libOGC docs did not give me a lot of info. It turns out a `GXTexObj` is just a `u32[8]`. Time to figure out what those values are for.

For this I checked out what the `GXTexObj texObj` is used for. First of all, a texture is loaded with 
```C
TPL_OpenTPLFromMemory(&spriteTPL, (void *)textures_tpl,textures_tpl_size);
TPL_GetTexture(&spriteTPL,prideyoshi,&texObj);
```
The first call seems to just load a texture from the disc. The second call actually seems to assign stuff to the texture object. Looking at this function in `tpl.c` the following call seems most interesting:
```C
GX_InitTexObj(texObj,imghead->data,imghead->width,imghead->height,imghead->fmt,imghead->wraps,imghead->wrapt,bMipMap);
```
Judging from the rest of the function, `imghead` seems to just be a struct with metadata about the image (I don't know how this is gathered, but seems irrelevant)

On to `GX_InitTexObj` then. We see
```C
	obj->val[0] = (obj->val[0]&~0x03)|(wrap_s&3);
	obj->val[0] = (obj->val[0]&~0x0c)|(_SHIFTL(wrap_t,2,2));
	obj->val[0] = (obj->val[0]&~0x10)|0x10;
	
	if(mipmap) {
		((u8*)obj->val)[31] |= 0x0001;
		if(fmt==0x0008 || fmt==0x0009 || fmt==0x000a) 
			obj->val[0] = (obj->val[0]&~0xe0)|0x00a0;
		else
			obj->val[0] = (obj->val[0]&~0xe0)|0x00c0;
	} else 
		obj->val[0]= (obj->val[0]&~0xE0)|0x0080;
	
	obj->val[5] = fmt;
	obj->val[2] = (obj->val[2]&~0x3ff)|((wd-1)&0x3ff);
	obj->val[2] = (obj->val[2]&~0xFFC00)|(_SHIFTL((ht-1),10,10));
	obj->val[2] = (obj->val[2]&~0xF00000)|(_SHIFTL(fmt,20,4));
	obj->val[3] = (obj->val[3]&~0x01ffffff)|(_SHIFTR((((u32)img_ptr)&~0xc0000000),5,24));
```
So it seems that
```C
texObj[0] = [6: ][5: mipmap][4: always 1?][3-2: wrap_t][1-0: wrap_s]
```

