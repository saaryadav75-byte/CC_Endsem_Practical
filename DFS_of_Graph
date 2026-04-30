class Solution {
  public:
  
    void dfsHelper(int node, vector<vector<int>>& adj, vector<int>& visited, vector<int>& ans) {
        visited[node] = 1;
        ans.push_back(node);
        
        for (int neighbor : adj[node]) {
            if (!visited[neighbor]) {
                dfsHelper(neighbor, adj, visited, ans);
            }
        }
    }
  
    vector<int> dfs(vector<vector<int>>& adj) {
        int V = adj.size();
        vector<int> visited(V, 0);
        vector<int> ans;
        
        dfsHelper(0, adj, visited, ans);
        
        return ans;
    }
};
