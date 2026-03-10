# Application-level-BFS-program-2
# Graph representing city connections
graph = {
    'CityA': ['CityB', 'CityC'],
    'CityB': ['CityD', 'CityE'],
    'CityC': ['CityF'],
    'CityD': [],
    'CityE': [],
    'CityF': []
}

# BFS using list (stack-like structure)
def bfs_stack(graph, start):
    visited = []
    stack = [start]

    while stack:
        node = stack.pop(0)   # remove first element

        if node not in visited:
            visited.append(node)

            for neighbor in graph[node]:
                stack.append(neighbor)

    return visited

# Run BFS
result = bfs_stack(graph, 'CityA')
print("BFS Traversal:", result)




BFS Traversal: ['CityA', 'CityB', 'CityC', 'CityD', 'CityE', 'CityF']
