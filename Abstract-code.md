% Important note: the input mast contain numbers only.

rng default; % For reproducibility

% Import the data:
[~, ~, raw] = xlsread('C:\Users\bm\Documents\MATLAB\table1text.xlsx','גיליון1','A2:D6');

% Create output variable:
data = reshape([raw{:}],size(raw));

% Find out data size:
[rows, columns] = size(data);

symbol = ['.', '+', '*', 'o', 's', 'd', 'v', '^', 'p', 'h', '<', '>'];

counter = 1; % Counter for the symbols

for i = 1:columns-1
    for j = i+1:columns
        matrix = [data(:,i), data(:,j)]; % This matrix always have 2 columns - i and j
        figure;
        plot(matrix(:,1), matrix(:,2), strcat('k',symbol(counter)));
        title 'Randomly Generated Data';
        
        opts = statset('Display','final');
        [idx,C] = kmeans(matrix,2,'Distance','cityblock',...
            'Replicates',1,'Options',opts);
        
        figure;
        plot(matrix(idx==1,1),matrix(idx==1,2),strcat('r',symbol(counter)),'MarkerSize',6)
        hold on
        plot(matrix(idx==2,1),matrix(idx==2,2),strcat('b',symbol(counter)),'MarkerSize',6)
        plot(C(:,1),C(:,2),'kx','MarkerSize',15,'LineWidth',3)
        legend('Cluster 1','Cluster 2','Centroids','Location','NW')
        title 'Cluster Assignments and Centroids'
        hold off
        
        counter = counter + 1;
        if counter == 13
            counter = 1;
        end
    end
end