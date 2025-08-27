Very little work on this.  These are the changes that I had made at one time.  Not sure of status:
```
diff --git a/TPL/hdf5/runcmake.sh b/TPL/hdf5/runcmake.sh
index 43ad4bb936..5c4559009b 100644
--- a/TPL/hdf5/runcmake.sh
+++ b/TPL/hdf5/runcmake.sh
@@ -66,6 +66,7 @@ cmake .. -DCMAKE_C_COMPILER:FILEPATH=${CC} \
         -DHDF5_ENABLE_PARALLEL:BOOL=${MPI} \
         -DHDF5_ENABLE_Z_LIB_SUPPORT:BOOL=ON \
         -DHDF5_BUILD_CPP_LIB:BOOL=OFF \
+        -DHDF5_ENABLE_SUBFILING_VFD:BOOL=YES \
         -DHDF5_BUILD_FORTRAN:BOOL=OFF \
         -DHDF5_BUILD_HL_LIB:BOOL=ON \
         -DHDF5_DISABLE_COMPILER_WARNINGS:BOOL=ON \
diff --git a/packages/seacas/libraries/exodus/src/ex_utils.c b/packages/seacas/libraries/exodus/src/ex_utils.c
index e92cffdea5..7f1f84914b 100644
--- a/packages/seacas/libraries/exodus/src/ex_utils.c
+++ b/packages/seacas/libraries/exodus/src/ex_utils.c
@@ -1764,11 +1764,6 @@ void ex__compress_variable(int exoid, int varid, int type)
 #endif
       }
     }
-#if defined(PARALLEL_AWARE_EXODUS)
-    if (file->is_parallel) {
-      nc_var_par_access(exoid, varid, NC_COLLECTIVE);
-    }
-#endif
   }
 #endif
 }
diff --git a/packages/seacas/libraries/ioss/src/main/io_shell.C b/packages/seacas/libraries/ioss/src/main/io_shell.C
index da07b5c6c9..a9f5d9f820 100644
--- a/packages/seacas/libraries/ioss/src/main/io_shell.C
+++ b/packages/seacas/libraries/ioss/src/main/io_shell.C
@@ -71,7 +71,12 @@ namespace {
 int main(int argc, char *argv[])
 {
 #ifdef SEACAS_HAVE_MPI
-  MPI_Init(&argc, &argv);
+  /* Initialize MPI with threading support */
+  int mpi_thread_required = MPI_THREAD_MULTIPLE;
+  int mpi_thread_provided = 0;
+  MPI_Init_thread(&argc, &argv, mpi_thread_required, &mpi_thread_provided);
+  if (mpi_thread_provided != mpi_thread_required)
+     MPI_Abort(Ioss::ParallelUtils::comm_world(), -1);
   ON_BLOCK_EXIT(MPI_Finalize);
 #endif
   Ioss::ParallelUtils pu{};
```