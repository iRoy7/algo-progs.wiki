* DP Format

// Dynamic Table Definition
int DT[2500][2500];

int some_Obsurefunc(int a, int b) {
   // base cases
   if (...) return ...;
   int &ret = DT[a][b];
   if (ret != -1) return ret;

   // 여기에서 답을 계산
   // object code
   ...
   return ret;
}