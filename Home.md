Welcome to the MCEditor wiki!

Hello, i found this way to report the following: Windows crashes with memory stuff on release of hundreds of thousands of memory pointers, 
this here is an alternative. It only consists of 3 memory allocations for a whole 3 dimensional array. Same trick could (maybe) be done with new statement if required. Malloc gets real mem instead of new of heap (virtual mem)...
For usage see: https://github.com/HakkaTjakka/MinecraftWorldEditor
file: https://github.com/HakkaTjakka/MinecraftWorldEditor/blob/77fd6bbaa0f8408c8777b8db26ac1559cdac59ba/PACMAN_CUBERITE/src/MCEditor/MCEditor.cpp#L33

{

    /////////////////////////////////Region Member Functions////////////////////////

    MCRegion::MCRegion(int x0, int z0, int y0,
                       int xl, int zl, int yl)
    {
        A  	    =   (BlockInfo***)      calloc(xl ,	        sizeof(BlockInfo**));
        A[0]    =   (BlockInfo**)	    calloc(xl*zl,	    sizeof(BlockInfo*));
        for(int i=0; i<xl; i++)
            A[i] = (*A+zl*i);

        A[0][0] =   (BlockInfo*)        calloc(xl*zl*yl,	sizeof(BlockInfo));
        for(int i=0; i<xl; i++)
            for(int j=0; j<zl; j++)
                A[i][j] = (*A[0]+zl*i*yl+yl*j);

        B  	    =   (BlockEntity****)   calloc(xl ,	        sizeof(BlockEntity***));
        B[0]    =   (BlockEntity***)	calloc(xl*zl,	    sizeof(BlockEntity**));
        for(int i=0; i<xl; i++)
            B[i] = (*B+zl*i);

        B[0][0] =   (BlockEntity**)     calloc(xl*zl*yl,	sizeof(BlockEntity*));
        memset(B[0][0], 0, xl*yl*zl*sizeof(BlockEntity*));
        for(int i=0; i<xl; i++) {
            for(int j=0; j<zl; j++) {
                B[i][j] = (*B[0]+zl*i*yl+yl*j);
            }
        }

        x_len = xl, z_len = zl, y_len = yl;
        x_ori = x0, z_ori = z0, y_ori = y0;
    }

    MCRegion::~MCRegion()
    {
        free(A[0][0]);
        free(A[0]);
        free(A);
        for (int i = 0; i < x_len; i++)
            for (int j = 0; j < z_len; j++)
                for (int k = 0; k < y_len; k++)
                    if (B[i][j][k]) delBlockEntity(B[i][j][k]);
        free(B[0][0]);
        free(B[0]);
        free(B);
    }

}