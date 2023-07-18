[#include](tg://search_hashtag?hashtag=include) <stdio.h>
[#include](tg://search_hashtag?hashtag=include) <stdlib.h>

[#define](tg://search_hashtag?hashtag=define) MAX_VERTICES 100

struct Node {
    int vertex;
    struct Node* next;
};

struct Graph {
    struct Node* adjacencyList[MAX_VERTICES];
    int visited[MAX_VERTICES];
};

struct Node* createNode(int vertex) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->vertex = vertex;
    newNode->next = NULL;
    return newNode;
}

void addEdge(struct Graph* graph, int src, int dest) {
    struct Node* newNode = createNode(dest);
    newNode->next = graph->adjacencyList[src];
    graph->adjacencyList[src] = newNode;

    newNode = createNode(src);
    newNode->next = graph->adjacencyList[dest];
    graph->adjacencyList[dest] = newNode;
}

void bfs(struct Graph* graph, int startVertex, FILE* outputFile) {
    struct Node* queue[MAX_VERTICES];
    int front = 0, rear = 0;

    graph->visited[startVertex] = 1;
    queue[rear++] = graph->adjacencyList[startVertex];

    fprintf(outputFile, "BFS Traversal: ");

    while (front < rear) {
        struct Node* currentNode = queue[front++];
        fprintf(outputFile, "%d ", currentNode->vertex);

        while (currentNode) {
            int vertex = currentNode->vertex;

            if (graph->visited[vertex] == 0) {
                graph->visited[vertex] = 1;
                queue[rear++] = graph->adjacencyList[vertex];
            }

            currentNode = currentNode->next;
        }
    }

    fprintf(outputFile, "\n");
}

void dfs_helper(struct Graph* graph, int vertex, FILE* outputFile) {
    graph->visited[vertex] = 1;
    fprintf(outputFile, "%d ", vertex);

    struct Node* currentNode = graph->adjacencyList[vertex];
    while (currentNode) {
        int adjVertex = currentNode->vertex;

        if (graph->visited[adjVertex] == 0) {
            dfs_helper(graph, adjVertex, outputFile);
        }

        currentNode = currentNode->next;
    }
}

void dfs(struct Graph* graph, int startVertex, FILE* outputFile) {
    fprintf(outputFile, "DFS Traversal: ");
    dfs_helper(graph, startVertex, outputFile);
    fprintf(outputFile, "\n");
}

int main() {
    FILE* inputFile = fopen("input.txt", "r");
    FILE* outputFile = fopen("output.txt", "w");

    struct Graph* graph = (struct Graph*)malloc(sizeof(struct Graph));

    int numVertices, numEdges;
    fscanf(inputFile, "%d %d", &numVertices, &numEdges);

    for (int i = 0; i < numEdges; i++) {
        int src, dest;
        fscanf(inputFile, "%d %d", &src, &dest);
        addEdge(graph, src, dest);
    }

    int startVertex;
    fscanf(inputFile, "%d", &startVertex);

    bfs(graph, startVertex, outputFile);
    dfs(graph, startVertex, outputFile);

    fclose(inputFile);
    fclose(outputFile);

    printf("Input:\n");
    inputFile = fopen("input.txt", "r");
    if (inputFile) {
        char ch;
        while ((ch = getc(inputFile)) != EOF) {
            putchar(ch);
        }
        fclose(inputFile);