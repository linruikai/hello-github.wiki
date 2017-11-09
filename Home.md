Welcome to the hello-github wiki!
` appMapFeedback.setProblemDescription(appMapFeedbackDto.getProblemDescription());
        appMapFeedback.setParkingId(parkingId);
        
        logger.infoLog("appMapFeedback:{}", appMapFeedback);
        appMapFeedbackMapper.saveAppMapFeedback(appMapFeedback);
        logger.infoLog("feedbackImage  feedbackId:{} imageUrl:{}", appMapFeedback.getId(),appMapFeedbackDto.getImageUrl());
        String[] urls = null;
        if (StringUtils.isNotBlank(appMapFeedbackDto.getImageUrl())) {
            urls = appMapFeedbackDto.getImageUrl().split(",");
        }
        appMapFeedbackMapper.saveAppMapFeedbackImage(appMapFeedback.getId(),
            urls);``> 
***
## `你再发是# 
***
