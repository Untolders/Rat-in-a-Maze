Consider a rat placed at position (0, 0) in an n x n square matrix maze[][]. The rat's goal is to reach the destination at position (n-1, n-1). The rat can move in four possible directions: 'U'(up), 'D'(down), 'L' (left), 'R' (right).

The matrix contains only two possible values:

0: A blocked cell through which the rat cannot travel.
1: A free cell that the rat can pass through.
Your task is to find all possible paths the rat can take to reach the destination, starting from (0, 0) and ending at (n-1, n-1), under the condition that the rat cannot revisit any cell along the same path. Furthermore, the rat can only move to adjacent cells that are within the bounds of the matrix and not blocked.
If no path exists, return an empty list.

Note: Return the final result vector in lexicographically smallest order.

Examples:
```
Input: maze[][] = [[1, 0, 0, 0], [1, 1, 0, 1], [1, 1, 0, 0], [0, 1, 1, 1]]
Output: ["DDRDRR", "DRDDRR"]
Explanation: The rat can reach the destination at (3, 3) from (0, 0) by two paths - DRDDRR and DDRDRR, when printed in sorted order we get DDRDRR DRDDRR.
```
```
Input: maze[][] = [[1, 0], [1, 0]]
Output: []
Explanation: No path exists as the destination cell (1, 1) is blocked.
```
```
Input: maze[][] = [[1, 1, 1], [1, 0, 1], [1, 1, 1]]
Output: ["DDRR", "RRDD"]
Explanation: The rat has two possible paths to reach the destination: DDRR and RRDD.
```
Constraints:
2 ≤ n ≤ 5
0 ≤ maze[i][j] ≤ 1


```cpp
class Solution {
  public:
      void solve(int i, int j, vector<vector<int>> &maze, int n, vector<string> &ans, string path, vector<vector<int>> &vis) {
        if(i == n - 1 && j == n - 1) {
            ans.push_back(path);
            return;
        }
        
        vis[i][j] = 1;
        
        if(i + 1 < n && !vis[i + 1][j] && maze[i + 1][j] == 1) {
            solve(i + 1, j, maze, n, ans, path + "D", vis);
        }
        
        if(j - 1 >= 0 && !vis[i][j - 1] && maze[i][j - 1] == 1) {
            solve(i, j - 1, maze, n, ans, path + "L", vis);
        }
        
        if(j + 1 < n && !vis[i][j + 1] && maze[i][j + 1] == 1) {
            solve(i, j + 1, maze, n, ans, path + "R", vis);
        }
        
        if(i - 1 >= 0 && !vis[i - 1][j] && maze[i - 1][j] == 1) {
            solve(i - 1, j, maze, n, ans, path + "U", vis);
        }
        
        vis[i][j] = 0;
    }
    
    vector<string> ratInMaze(vector<vector<int>>& maze) {
        int n = maze.size();
        vector<string> ans;
        vector<vector<int>> vis(n, vector<int>(n, 0));
        
        if(maze[0][0] == 1 && maze[n - 1][n - 1] == 1) {
            solve(0, 0, maze, n, ans, "", vis);
        }
        
        return ans;
    }
};
```

