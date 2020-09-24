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
texObj[0] = [7-5: 101: mipmap, fmt 8, 9, a; 110: mipmap, other fmt; 100: no mipmap][4: always 1?][3-2: wrap_t][1-0: wrap_s]
texObj[1] = ???
texObj[2] = [23-20: fmt][19-10: height - 1][9-0: width - 1]
texObj[3] = [24-0: img_ptr >> 5]
texObj[4] = ???
texObj[5] = fmt
texObj[6] = ???
texObj[7] = ???
```
Then, the next interesting call is
```C
GX_LoadTexObj(&texObj, GX_TEXMAP0);
```
in the demo. On to `gx.c`. This does something with a region, which is a `GXTexRegion` object, or equivalent to a `u32[4]`. I am not quite sure what this does yet.

After this, it calls `GX_LoadTexObjPreloaded`. This does a few interesting things:
```C
	obj->val[0] = (obj->val[0]&~0xff000000)|(_SHIFTL(_gxtexmode0ids[mapid],24,8));
	obj->val[1] = (obj->val[1]&~0xff000000)|(_SHIFTL(_gxtexmode1ids[mapid],24,8));
	obj->val[2] = (obj->val[2]&~0xff000000)|(_SHIFTL(_gxteximg0ids[mapid],24,8));
	obj->val[3] = (obj->val[3]&~0xff000000)|(_SHIFTL(_gxteximg3ids[mapid],24,8));
	
	region->val[0] = (region->val[0]&~0xff000000)|(_SHIFTL(_gxteximg1ids[mapid],24,8));
	region->val[1] = (region->val[1]&~0xff000000)|(_SHIFTL(_gxteximg2ids[mapid],24,8));

	GX_LOAD_BP_REG(obj->val[0]);
	GX_LOAD_BP_REG(obj->val[1]);
	GX_LOAD_BP_REG(obj->val[2]);

	GX_LOAD_BP_REG(region->val[0]);
	GX_LOAD_BP_REG(region->val[1]);

	GX_LOAD_BP_REG(obj->val[3]);
```
So, it seems that the first 4 attributes in the `GXTexObj` are BP-regs. I took a look at the data in my emulator, at the pointer of the `GXTexObj`, after it was initialized:
```
80 00 00 95
84 00 00 00
88 51 fc 7f
94 00 0f fb
00 00 00 00
00 00 00 05
00 00 00 00
04 00 02 02
```
So they do indeed seem to be BP registers. Indeed, the values in the corresponding BP regs are the same! `GXTexObj[7]` does not seem to be a BP reg, as its value does not correspond to the one in the BP reg.

Judging from YAGCD this seems to be correct. Only register that seems to be "missing" is `8c`, which looks to be sort of similar to `90`. `94` holds the address of the image in main memory, shifted. Looking at this address, and voila, I see my image data! I think there is something strange going on though, it should only be 24 bits long, not 25.

### Texture coordinates
So now that we have found the image data, I also need to find the texture coordinates for the texture. This should be given with the draw command. Unfortunately, the `ARRAY_BASE` and `ARRAY_STRIDE` registers seem to still be 0, so no data there... The demo does seem to have some explicit texture coordinates in the code. It sets some BP registers with
```C
GX_SetTevOp(GX_TEVSTAGE0, GX_DECAL);
GX_SetTevOrder(GX_TEVSTAGE0, GX_TEXCOORD0, GX_TEXMAP0, GX_COLOR0A0);
```
but that doesn't seem to help too much. However,
```C
	GX_SetNumTexGens(1);
	GX_SetTexCoordGen(GX_TEXCOORD0, GX_TG_MTX2x4, GX_TG_TEX0, GX_IDENTITY);
```
and
```C
	GX_TexCoord2f32(s, t);
```
in the draw command seem more promising. Let's look at the first one first. Judging from the function call, this just sets a matrix in XF memory to identity, which seems correct.

The second call should be the call setting the actual texture coordinates somewhere, so lets check it out. Unfortunately, it does not exist in `gx.c` so let's check out `gx.h`. This is apparently equal to 
```C
	FIFO_PUTF32(s);
	FIFO_PUTF32(t);
```
The data should be direct! I guess I just missed that. This makes it a lot easier, I should have the direct command data and I can start mapping the texture.

### Actual rendering

Trying to get the image on the screen posed a bit of a problem. Instead of giving a clear picture, I got the following:

![Shuffled texture](https://github.com/DenSinH/GameCubeResources/blob/master/Wiki/Discoveries/TextureBlocks.png)

I drew some (squiggly) lines on there, where you can see that I saw a sort of "block structure" in the image. Turns out, that is exactly what was happening. The texture was not stored as a normal image, but rather as blocks of pixels. [This website](https://fgiesen.wordpress.com/2011/01/17/texture-tiling-and-swizzling/) perfectly explained what was going on, and the sample code it gave for determining a pixel's color worked, the following GLSL code is what I ended up using:

```C
uint index_from_pos(uint x, uint y, uint width, uint height, uint block_size_shift) {
    // block size in power of 2
    uint tile_x = x >> block_size_shift;
    uint tile_y = y >> block_size_shift;
    x &= (1 << block_size_shift) - 1u;  // in-tile
    y &= (1 << block_size_shift) - 1u;  // in-tile

    return (tile_y * (width >> block_size_shift) + tile_x) * (1 << (block_size_shift + block_size_shift)) // * (tileW * tileH)
           + (y << block_size_shift) + x;
}
```
and it gave me a sweet result:

![First texture](https://github.com/DenSinH/GameCubeResources/blob/master/Wiki/Discoveries/firsttexture.png)